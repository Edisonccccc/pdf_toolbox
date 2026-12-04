#!/usr/bin/env python3
"""
pdf_edit.py - 真正替换 PDF 里的文字（原文字从文件底层删除，而不是盖住）。

安装:
    pip install pymupdf

三个命令:

  1) 查找替换（最常用）
     python pdf_edit.py replace in.pdf -o out.pdf -f "Acme Robotics" -r "Globex Inc."
     python pdf_edit.py replace in.pdf -o out.pdf --map changes.json   # {"旧": "新", ...}

  2) 导出全部文字 -> 改 JSON -> 应用（适合逐段精修）
     python pdf_edit.py extract in.pdf -o edits.json
     # 打开 edits.json，只改想改的那几条的 "new" 字段
     python pdf_edit.py apply in.pdf edits.json -o out.pdf

  3) 常用选项
     --font 字体.ttf    新文字用这个字体（中文推荐指定一个，比如思源黑体/微软雅黑）
     --fit              新文字比原文长时，自动缩小字号放进原来的宽度
     --no-reuse-font    不尝试复用 PDF 里原来的字体
     --pages 1,3-5      只处理这些页（replace / extract）

原理:
  对每段要改的文字: 用 redaction 删掉原文字（保留图片和线条），
  然后在原来的基线位置、用原来的字号和颜色写入新文字。
  字体优先复用 PDF 内嵌的原字体（如果它包含新文字的所有字形），
  否则用 --font 指定的字体，再否则用最接近的标准字体 / 内置中文字体。
"""
import argparse
import difflib
import json
import re
import sys

import pymupdf

# ---------- 字体 ----------

BASE14 = {  # (serif, mono, bold, italic) -> PyMuPDF 内置字体代号
    (False, False, False, False): "helv", (False, False, True, False): "hebo",
    (False, False, False, True): "heit", (False, False, True, True): "hebi",
    (True, False, False, False): "tiro", (True, False, True, False): "tibo",
    (True, False, False, True): "tiit", (True, False, True, True): "tibi",
    (False, True, False, False): "cour", (False, True, True, False): "cobo",
    (False, True, False, True): "coit", (False, True, True, True): "cobi",
}


def covers(font, text):
    try:
        return all(c.isspace() or font.has_glyph(ord(c)) for c in text)
    except Exception:
        return False


class FontPicker:
    def __init__(self, doc, user_font=None, reuse=True):
        self.doc, self.reuse = doc, reuse
        self.user = pymupdf.Font(fontfile=user_font) if user_font else None
        self.cache = {}

    def _embedded(self, page, fontname):
        """尝试取出 PDF 里内嵌的原字体。"""
        key = ("emb", fontname)
        if key in self.cache:
            return self.cache[key]
        font = None
        norm = lambda s: re.sub(r"[^a-z0-9]", "", s.split("+")[-1].lower())
        want = norm(fontname)
        for f in page.get_fonts(full=True):
            xref, have = f[0], norm(f[3])
            if have and want and (have == want or have.startswith(want) or want.startswith(have)):
                try:
                    name, ext, _type, buf = self.doc.extract_font(xref)
                    if buf and ext not in ("n/a", ""):
                        font = pymupdf.Font(fontbuffer=buf)
                except Exception:
                    font = None
                break
        self.cache[key] = font
        return font

    def pick(self, page, span, text):
        name = span["font"]
        flags = span["flags"]
        if self.reuse:
            f = self._embedded(page, name)
            if f and covers(f, text):
                return f, "原字体"
        if self.user and covers(self.user, text):
            return self.user, "指定字体"
        low = name.lower()
        mono = bool(flags & 8) or bool(re.search(r"courier|mono|consol", low))
        serif = not mono and (bool(flags & 4) or bool(re.search(r"times|serif|song|ming|georgia|garamond|roman", low))) and "sans" not in low
        bold = bool(flags & 16) or bool(re.search(r"bold|black|heavy|semibold|demi", low))
        italic = bool(flags & 2) or bool(re.search(r"italic|oblique", low))
        code = BASE14[(serif, mono, bold, italic)]
        f = self.cache.setdefault(code, pymupdf.Font(code))
        if covers(f, text):
            return f, "标准字体"
        f = self.cache.setdefault("cjk", pymupdf.Font("cjk"))
        return f, "内置中文字体"


# ---------- 读取文字 ----------

def parse_pages(spec, n):
    if not spec:
        return list(range(n))
    out = []
    for part in spec.split(","):
        a, _, b = part.partition("-")
        out += list(range(int(a) - 1, int(b or a)))
    return [p for p in out if 0 <= p < n]


def iter_lines(page):
    """逐行返回 (line_dict, [span,...])，只要水平文字。"""
    d = page.get_text("dict", flags=pymupdf.TEXTFLAGS_TEXT & ~pymupdf.TEXT_PRESERVE_LIGATURES)
    for b in d["blocks"]:
        for line in b.get("lines", []):
            spans = [s for s in line["spans"] if s["text"]]
            if spans:
                yield line, spans


def horizontal(line):
    dx, dy = line["dir"]
    return abs(dy) < 1e-3 and dx > 0


# ---------- 改写 ----------

def rgb(c):
    return ((c >> 16) & 255) / 255, ((c >> 8) & 255) / 255, (c & 255) / 255


def apply_edits(doc, edits, fonts, fit=False, log=print):
    """edits: [{page, bbox, origin, size, color, font, flags, text, new}]"""
    by_page = {}
    for e in edits:
        if e["new"] != e["text"]:
            by_page.setdefault(e["page"], []).append(e)
    done = 0
    for pno, items in sorted(by_page.items()):
        page = doc[pno]
        # 先在删除前确定字体（复用原字体需要页面上还有该字体的引用）
        plans = []
        for e in items:
            if e.get("runs"):
                runs = [(t, st, fonts.pick(page, st, t)[0]) for t, st in e["runs"]]
                plans.append((e, runs, "分段保留原样式"))
                continue
            font, src = fonts.pick(page, e, e["new"]) if e["new"].strip() else (None, "")
            plans.append((e, font, src))
        # 1) 删除原文字：矩形上下各收 20%，避免误删相邻行
        for e in items:
            r = pymupdf.Rect(e["bbox"])
            h = r.height
            r = pymupdf.Rect(r.x0 + 0.3, r.y0 + h * 0.2, r.x1 - 0.3, r.y1 - h * 0.2)
            page.add_redact_annot(r, fill=False)
        page.apply_redactions(images=pymupdf.PDF_REDACT_IMAGE_NONE,
                              graphics=pymupdf.PDF_REDACT_LINE_ART_NONE)
        # 2) 写入新文字
        for e, font, src in plans:
            if isinstance(font, list):  # 多段样式
                k = 1.0
                if fit and font:
                    # 允许的宽度：原框宽度，或用新字体排原文字的宽度（字体比原来宽时不该因此缩小）
                    f0, s0 = font[0][2], font[0][1]["size"]
                    w_old = max(pymupdf.Rect(e["bbox"]).width, f0.text_length(e["text"], fontsize=s0))
                    if e.get("limit"):  # 可用空间一直到同一行下一个没改的词（或页边）
                        w_old = max(w_old, e["limit"] - e["origin"][0])
                    w_new = sum(f.text_length(t, fontsize=st["size"]) for t, st, f in font)
                    if w_new > w_old > 0:
                        k = max(w_old / w_new, 0.5)
                pos = pymupdf.Point(e["origin"])
                for t, st, f in font:
                    tw = pymupdf.TextWriter(page.rect)
                    tw.append(pos, t, font=f, fontsize=st["size"] * k)
                    tw.write_text(page, color=rgb(st["color"]))
                    pos = tw.last_point
                if e["new"].strip():
                    log(f"  p{pno + 1}: 「{e['text']}」 → 「{e['new']}」 ({src}{', 缩小到 %d%%' % (k * 100) if k < 1 else ''})")
                else:
                    log(f"  p{pno + 1}: 删除 「{e['text']}」")
                done += 1
                continue
            if font is None:
                log(f"  p{pno + 1}: 删除 「{e['text']}」")
                done += 1
                continue
            size = e["size"]
            if fit:
                w_old = max(pymupdf.Rect(e["bbox"]).width, font.text_length(e["text"], fontsize=size))
                w_new = font.text_length(e["new"], fontsize=size)
                if w_new > w_old > 0:
                    size = max(size * w_old / w_new, size * 0.5)
            tw = pymupdf.TextWriter(page.rect)
            tw.append(e["origin"], e["new"], font=font, fontsize=size)
            tw.write_text(page, color=rgb(e["color"]))
            log(f"  p{pno + 1}: 「{e['text']}」 → 「{e['new']}」 ({src}{', 缩小到 %.1fpt' % size if size != e['size'] else ''})")
            done += 1
    return done


def span_record(pno, s, text=None, bbox=None):
    return {"page": pno, "text": text if text is not None else s["text"],
            "bbox": list(bbox or s["bbox"]), "origin": list(s["origin"]),
            "size": round(s["size"], 3), "color": s["color"], "font": s["font"], "flags": s["flags"]}


def build_replacements(doc, pairs, pages):
    """把查找替换变成 edits。优先只改包含目标的那一段；跨段的就整行重写。"""
    edits, counts = [], {f: 0 for f, _ in pairs}
    for pno in pages:
        page = doc[pno]
        for line, spans in iter_lines(page):
            if not horizontal(line):
                continue
            line_text = "".join(s["text"] for s in spans)
            new_line = line_text
            for f, r in pairs:
                if f in new_line:
                    counts[f] += new_line.count(f)
                    new_line = new_line.replace(f, r)
            if new_line == line_text:
                continue
            per_span = []
            for s in spans:
                t = s["text"]
                for f, r in pairs:
                    t = t.replace(f, r)
                per_span.append(t)
            if "".join(per_span) == new_line:  # 每处都落在单个 span 里
                for s, t in zip(spans, per_span):
                    if t != s["text"]:
                        rec = span_record(pno, s)
                        rec["new"] = t
                        edits.append(rec)
            else:  # 目标跨了几个 span：整行重写，每个字保留它原来那段的样式
                chars = [(c, i) for i, s in enumerate(spans) for c in s["text"]]
                for f, r in pairs:
                    out, k = [], 0
                    while k < len(chars):
                        if "".join(c for c, _ in chars[k:k + len(f)]) == f:
                            # 逐字对齐：没变的字保留原样式，变了的字取它所替换的那个字的样式
                            seg = chars[k:k + len(f)]
                            for op, i1, i2, j1, j2 in difflib.SequenceMatcher(None, f, r, autojunk=False).get_opcodes():
                                if op == "equal":
                                    out += seg[i1:i2]
                                elif j2 > j1:
                                    for j in range(j1, j2):
                                        src = min(i1 + (j - j1), i2 - 1) if i2 > i1 else (i1 if i1 < len(seg) else i1 - 1)
                                        out.append((r[j], seg[min(src, len(seg) - 1)][1]))
                            k += len(f)
                        else:
                            out.append(chars[k]); k += 1
                    chars = out
                runs = []
                for c, i in chars:
                    if runs and runs[-1][1] == i:
                        runs[-1][0] += c
                    else:
                        runs.append([c, i])
                bbox = pymupdf.Rect(spans[0]["bbox"])
                for s in spans[1:]:
                    bbox |= pymupdf.Rect(s["bbox"])
                rec = span_record(pno, spans[0], text=line_text, bbox=bbox)
                rec["new"] = new_line
                rec["runs"] = [[t, span_record(pno, spans[i])] for t, i in runs]
                edits.append(rec)
    return edits, counts


# ---------- 命令 ----------

def cmd_extract(a):
    doc = pymupdf.open(a.input)
    out = []
    for pno in parse_pages(a.pages, len(doc)):
        for line, spans in iter_lines(doc[pno]):
            if not horizontal(line):
                continue
            for s in spans:
                if s["text"].strip():
                    rec = span_record(pno, s)
                    rec["new"] = s["text"]
                    rec["id"] = len(out)
                    out.append(rec)
    with open(a.output, "w", encoding="utf-8") as fh:
        json.dump(out, fh, ensure_ascii=False, indent=1)
    print(f"导出 {len(out)} 段文字到 {a.output}。把要改的那几条的 \"new\" 改掉，然后运行 apply。")


def cmd_apply(a):
    doc = pymupdf.open(a.input)
    with open(a.edits, encoding="utf-8") as fh:
        edits = json.load(fh)
    fonts = FontPicker(doc, a.font, not a.no_reuse_font)
    n = apply_edits(doc, edits, fonts, a.fit)
    save(doc, a.output, n)


def cmd_replace(a):
    doc = pymupdf.open(a.input)
    pairs = []
    if a.map:
        with open(a.map, encoding="utf-8") as fh:
            pairs += list(json.load(fh).items())
    if a.find:
        if len(a.find) != len(a.replace or []):
            sys.exit("每个 -f 都要配一个 -r")
        pairs += list(zip(a.find, a.replace))
    if not pairs:
        sys.exit("没有要替换的内容：用 -f/-r 或 --map")
    edits, counts = build_replacements(doc, pairs, parse_pages(a.pages, len(doc)))
    for f, c in counts.items():
        print(f"「{f}」找到 {c} 处" + ("" if c else "  (提示: 可能被 PDF 拆到了不同行，或者是图片里的文字)"))
    fonts = FontPicker(doc, a.font, not a.no_reuse_font)
    n = apply_edits(doc, edits, fonts, a.fit)
    save(doc, a.output, n)


def save(doc, path, n):
    doc.save(path, garbage=3, deflate=True)
    print(f"完成：改了 {n} 段，已保存到 {path}")


def main():
    p = argparse.ArgumentParser(description="真正替换 PDF 里的文字")
    sub = p.add_subparsers(dest="cmd", required=True)

    def common(sp):
        sp.add_argument("--font", help="新文字使用的 TTF/OTF 字体文件")
        sp.add_argument("--fit", action="store_true", help="新文字过长时缩小字号适配原宽度")
        sp.add_argument("--no-reuse-font", action="store_true", help="不复用 PDF 内嵌的原字体")

    e = sub.add_parser("extract", help="把所有文字导出成可编辑的 JSON")
    e.add_argument("input"); e.add_argument("-o", "--output", default="edits.json")
    e.add_argument("--pages", help="例如 1,3-5")
    e.set_defaults(func=cmd_extract)

    ap = sub.add_parser("apply", help="按 JSON 里的 new 字段改写")
    ap.add_argument("input"); ap.add_argument("edits"); ap.add_argument("-o", "--output", required=True)
    common(ap); ap.set_defaults(func=cmd_apply)

    r = sub.add_parser("replace", help="查找替换")
    r.add_argument("input"); r.add_argument("-o", "--output", required=True)
    r.add_argument("-f", "--find", action="append"); r.add_argument("-r", "--replace", action="append")
    r.add_argument("--map", help='JSON 文件: {"旧": "新"}')
    r.add_argument("--pages", help="例如 1,3-5")
    common(r); r.set_defaults(func=cmd_replace)

    a = p.parse_args()
    a.func(a)


if __name__ == "__main__":
    main()
