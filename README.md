<p align="center"><img src="logo.svg" width="96" alt=""></p>

# 爱迪生（Edison）的神秘 PDF 工具箱 v1.1

*Provided by Edison*

在浏览器里处理 PDF：编辑文字（真正替换，不是盖住）、合并、拆分、整理页面、压缩、加水印、加页码、图片转 PDF、PDF 转图片、加密、解除密码、提取文字。

所有处理都在用户自己的浏览器里完成（PyMuPDF 跑在 Pyodide / WebAssembly 里），文件不会上传到服务器。所以这是一个纯静态网站，不需要后端。

## 部署到 GitHub Pages（免费）

1. 仓库保持公开。
2. 打开仓库的 **Settings → Pages**，Source 选 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
3. 一两分钟后网站会出现在 `https://edisonccccc.github.io/pdf_toolbox/`。

根目录的 `.nojekyll` 让 GitHub 原样发布文件，不要删。GitHub Pages 每月有约 100 GB 的软性流量上限，每个新访客第一次要下载约 30 MB 引擎；访客多了可以换到下面的 Render。

## 部署到 Render

1. 把这个文件夹推到一个公开的 GitHub 仓库（AGPL 要求用户能拿到源代码，见下方「开源协议」）。
2. 打开 `index.html`，把 `SOURCE_URL` 改成这个仓库的地址（见下方「开源协议」）。
3. 在 Render 里选 **New → Blueprint**，连上这个仓库。Render 会读取 `render.yaml`，自动建一个免费的静态网站。
   - 也可以选 **New → Static Site**：Build Command 留空或填 `echo ok`，Publish Directory 填 `.`。这样 `render.yaml` 里的缓存设置不会生效，需要在网站的 Headers 设置里手动加。
4. 部署完成后打开 Render 给的网址，等顶部的引擎进度条走完就能用。

第一次打开要下载约 30 MB 的引擎，之后浏览器会缓存。

## 本地运行

```bash
cd pdf-toolbox
python3 -m http.server 8000
# 打开 http://localhost:8000
```

不能直接双击 `index.html` 打开，浏览器不允许本地文件加载引擎。

## 文件结构

| 路径 | 内容 |
|---|---|
| `index.html` | 整个网页（界面和交互） |
| `webapp.txt` | 编辑文字功能的 Python 代码（Python 源码，用 .txt 扩展名提供） |
| `tools.txt` | 合并、拆分等工具的 Python 代码 |
| `pdf_edit.txt` | 替换文字的核心逻辑，与 `src/pdf_edit.py` 相同 |
| `engine/` | PyMuPDF 1.26.0 的 WebAssembly 版（Artifex 官方构建） |
| `py/` | Pyodide 0.27.7（浏览器里的 Python 运行环境） |
| `src/pdf_edit.py` | 同一套替换逻辑的命令行版本，装了 `pip install pymupdf` 就能用 |

修改 Python 代码时改对应的 `.txt` 文件即可，网页启动时会读取它们。

## 开源协议（重要）

PyMuPDF 采用 **AGPL-3.0**（或购买 Artifex 商业授权）。把这个网站公开给别人用，就需要：

- 整个网站以 AGPL-3.0 开源（本仓库已附 `LICENSE`）；
- 让用户能拿到源代码：在 `index.html` 里把 `SOURCE_URL` 设成你的公开仓库地址，页脚会显示「本站源代码」链接；
- 如果你修改了代码，公开的仓库也要包含修改后的版本。

如果不想开源（比如做闭源商业产品），需要向 Artifex 购买 PyMuPDF 商业授权。

Pyodide 采用 MPL-2.0，可以随网站一起分发。
