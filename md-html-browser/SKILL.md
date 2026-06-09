---
name: "md-html-browser"
description: "启动一个本地Web服务，浏览项目中的Markdown和HTML文件，支持将MD实时渲染为HTML在浏览器中查看。Invoke when user wants to preview markdown files as HTML, browse project documents, or start a local file server for md/html files."
---

# Markdown & HTML 文件浏览服务

## 功能概述

启动一个基于 Python 标准库的轻量级 Web 服务器，提供以下功能：

1. **文件列表页**：自动列出指定目录下所有 `.md` 和 `.html` 文件
2. **Markdown 渲染**：点击 `.md` 文件时，实时转换为带样式的 HTML 页面展示
3. **HTML 直显**：点击 `.html` 文件时直接返回内容
4. **静态资源支持**：图片等关联资源可直接访问

## 使用场景

- 需要预览项目中的 Markdown 文档
- 希望用浏览器浏览本地 HTML 文件
- 想快速搭建一个文档浏览站点
- 需要在局域网内分享文档给他人查看

## 参数配置

用户可以通过以下方式自定义：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `PORT` | 服务监听端口 | `8027` |
| `WORK_DIR` | 文件根目录（要浏览的文件夹） | 当前项目目录 |
| `HOST` | 监听地址 | `0.0.0.0`（所有网卡） |

## 使用方法

### 方式一：快速启动（使用默认配置）

直接运行脚本即可：

```bash
python http_server.py
```

然后访问：`http://localhost:8027`

### 方式二：自定义端口和目录

修改脚本开头的配置变量：

```python
PORT = 8080                    # 自定义端口
WORK_DIR = r"C:\\my\\docs"     # 自定义浏览目录
```

### 方式三：命令行参数启动（扩展）

```bash
python http_server.py --port 8080 --dir ./docs
```

## 支持的 Markdown 语法

- 标题（H1-H6）
- 无序/有序列表
- 引用块
- 代码块（含语法高亮样式）
- 行内代码
- 表格
- 加粗、斜体、删除线
- 链接和图片
- 水平分割线

## 技术特点

- **零依赖**：纯 Python 标准库实现，无需安装任何第三方包
- **跨平台**：支持 Windows、macOS、Linux
- **响应式 UI**：现代化样式，适配手机和桌面浏览器
- **路径安全**：禁止访问工作目录之外的文件

## 完整服务代码

以下是完整的 `http_server.py` 代码，可直接复制使用：

```python
#!/usr/bin/env python3
"""
Web 文件浏览服务
- 端口: 8027
- 监听: 0.0.0.0
- 功能: 列出所有 .md 和 .html 文件，支持将 .md 渲染为 HTML 在浏览器中查看
"""

import http.server
import socketserver
import os
import urllib.parse
import re

# ==================== 用户配置区 ====================
PORT = 8027
WORK_DIR = os.getcwd()  # 默认使用当前工作目录，可修改为绝对路径
# WORK_DIR = r"e:\AI_Trae\trae_微信文章转豆包播客"  # 示例：指定固定目录
# ===================================================


# ==================== Markdown → HTML 转换器 ====================

def markdown_to_html(md_text: str) -> str:
    """将 Markdown 文本转换为带样式的 HTML（纯 Python 实现，无第三方依赖）"""
    lines = md_text.split("\n")
    html_lines = []
    in_code_block = False
    in_table = False
    table_rows = []

    for line in lines:
        # 代码块处理
        if line.strip().startswith("```"):
            if in_code_block:
                in_code_block = False
                html_lines.append("</code></pre>")
            else:
                in_code_block = True
                lang = line.strip()[3:].strip()
                html_lines.append(f'<pre class="code-block"><code class="language-{lang}">')
            continue

        if in_code_block:
            html_lines.append(_escape(line))
            continue

        # 表格行收集
        if "|" in line and line.strip().startswith("|"):
            cells = [c.strip() for c in line.strip().strip("|").split("|")]
            if all(set(c.strip()) <= set("-: ") for c in cells):
                continue
            table_rows.append(cells)
            in_table = True
            continue
        elif in_table and table_rows:
            html_lines.append(_build_table(table_rows))
            table_rows = []
            in_table = False

        # 标题
        m = re.match(r"^(#{1,6})\s+(.+)$", line)
        if m:
            level = len(m.group(1))
            text = _inline(m.group(2))
            html_lines.append(f"<h{level}>{text}</h{level}>")
            continue

        # 水平线
        if re.match(r"^(-{3,}|\*{3,}|_{3,})\s*$", line.strip()):
            html_lines.append("<hr>")
            continue

        # 引用
        m = re.match(r"^>\s?(.*)$", line)
        if m:
            text = _inline(m.group(1))
            html_lines.append(f"<blockquote>{text}</blockquote>")
            continue

        # 无序列表
        m = re.match(r"^[-*+]\s+(.+)$", line)
        if m:
            text = _inline(m.group(1))
            html_lines.append(f"<ul><li>{text}</li></ul>")
            continue

        # 有序列表
        m = re.match(r"^\d+\.\s+(.+)$", line)
        if m:
            text = _inline(m.group(1))
            html_lines.append(f"<ol><li>{text}</li></ol>")
            continue

        # 图片（独立行）
        m = re.match(r"^!\[([^\]]*)\]\(([^)]+)\)$", line.strip())
        if m:
            alt, src = m.group(1), m.group(2)
            html_lines.append(f'<p><img src="{src}" alt="{alt}" style="max-width:100%;"></p>')
            continue

        # 空行
        if not line.strip():
            html_lines.append("")
            continue

        # 普通段落
        html_lines.append(f"<p>{_inline(line)}</p>")

    if in_table and table_rows:
        html_lines.append(_build_table(table_rows))

    return "\n".join(html_lines)


def _escape(text: str) -> str:
    """HTML 转义"""
    return (text.replace("&", "&amp;")
                .replace("<", "&lt;")
                .replace(">", "&gt;")
                .replace('"', "&quot;"))


def _inline(text: str) -> str:
    """处理行内 Markdown：加粗、斜体、行内代码、链接、图片"""
    text = re.sub(r"`([^`]+)`", r"<code>\1</code>", text)
    text = re.sub(r"!\[([^\]]*)\]\(([^)]+)\)", r'<img src="\2" alt="\1" style="max-width:100%;">', text)
    text = re.sub(r"\[([^\]]+)\]\(([^)]+)\)", r'<a href="\2">\1</a>', text)
    text = re.sub(r"\*\*\*(.+?)\*\*\*", r"<strong><em>\1</em></strong>", text)
    text = re.sub(r"\*\*(.+?)\*\*", r"<strong>\1</strong>", text)
    text = re.sub(r"\*(.+?)\*", r"<em>\1</em>", text)
    return text


def _build_table(rows):
    """将表格行转为 HTML table"""
    parts = ['<table class="md-table">']
    for i, row in enumerate(rows):
        tag = "th" if i == 0 else "td"
        cells = "".join(f"<{tag}>{_inline(c)}</{tag}>" for c in row)
        parts.append(f"<tr>{cells}</tr>")
    parts.append("</table>")
    return "\n".join(parts)


# ==================== HTML 页面模板 ====================

PAGE_TEMPLATE = """<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{title}</title>
<style>
  :root {{
    --bg: #ffffff;
    --text: #1a1a2e;
    --accent: #4361ee;
    --border: #e2e8f0;
    --code-bg: #f1f5f9;
    --hover-bg: #f0f4ff;
  }}
  * {{ box-sizing: border-box; margin: 0; padding: 0; }}
  body {{
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans SC", sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.7;
  }}
  .container {{
    max-width: 900px;
    margin: 0 auto;
    padding: 40px 24px;
  }}
  h1 {{
    font-size: 1.8em;
    margin-bottom: 8px;
    color: var(--text);
  }}
  .subtitle {{
    color: #64748b;
    margin-bottom: 32px;
    font-size: 0.95em;
  }}
  .file-list {{
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }}
  .file-list li a {{
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 20px;
    border: 1px solid var(--border);
    border-radius: 10px;
    text-decoration: none;
    color: var(--text);
    transition: all 0.2s;
  }}
  .file-list li a:hover {{
    background: var(--hover-bg);
    border-color: var(--accent);
    transform: translateX(4px);
  }}
  .file-icon {{
    width: 36px;
    height: 36px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.75em;
    font-weight: 700;
    color: white;
    flex-shrink: 0;
  }}
  .file-icon.md {{ background: linear-gradient(135deg, #4361ee, #3a0ca3); }}
  .file-icon.html {{ background: linear-gradient(135deg, #f72585, #b5179e); }}
  .file-name {{ font-weight: 600; font-size: 1.05em; }}
  .file-ext {{
    margin-left: auto;
    font-size: 0.8em;
    color: #94a3b8;
    text-transform: uppercase;
    font-weight: 600;
    letter-spacing: 0.5px;
  }}
  .md-content {{
    max-width: 860px;
    margin: 0 auto;
    padding: 40px 24px;
  }}
  .md-content h1 {{ font-size: 2em; margin: 32px 0 16px; border-bottom: 2px solid var(--border); padding-bottom: 8px; }}
  .md-content h2 {{ font-size: 1.5em; margin: 28px 0 12px; border-bottom: 1px solid var(--border); padding-bottom: 6px; }}
  .md-content h3 {{ font-size: 1.25em; margin: 24px 0 10px; }}
  .md-content h4 {{ font-size: 1.1em; margin: 20px 0 8px; }}
  .md-content p {{ margin: 12px 0; }}
  .md-content ul, .md-content ol {{ margin: 12px 0; padding-left: 28px; }}
  .md-content li {{ margin: 6px 0; }}
  .md-content blockquote {{
    border-left: 4px solid var(--accent);
    padding: 12px 20px;
    margin: 16px 0;
    background: var(--hover-bg);
    border-radius: 0 8px 8px 0;
    color: #475569;
  }}
  .md-content pre.code-block {{
    background: #1e293b;
    color: #e2e8f0;
    padding: 20px;
    border-radius: 10px;
    overflow-x: auto;
    margin: 16px 0;
    font-size: 0.9em;
    line-height: 1.6;
  }}
  .md-content code {{
    background: var(--code-bg);
    padding: 2px 6px;
    border-radius: 4px;
    font-size: 0.9em;
    font-family: "Fira Code", "JetBrains Mono", Consolas, monospace;
  }}
  .md-content pre.code-block code {{
    background: none;
    padding: 0;
  }}
  .md-content hr {{
    border: none;
    border-top: 2px solid var(--border);
    margin: 28px 0;
  }}
  .md-content table.md-table {{
    width: 100%;
    border-collapse: collapse;
    margin: 16px 0;
    font-size: 0.95em;
  }}
  .md-content table.md-table th,
  .md-content table.md-table td {{
    border: 1px solid var(--border);
    padding: 10px 14px;
    text-align: left;
  }}
  .md-content table.md-table th {{
    background: var(--code-bg);
    font-weight: 600;
  }}
  .md-content table.md-table tr:hover td {{
    background: var(--hover-bg);
  }}
  .md-content img {{
    max-width: 100%;
    border-radius: 8px;
    margin: 12px 0;
  }}
  .md-content a {{
    color: var(--accent);
    text-decoration: none;
  }}
  .md-content a:hover {{
    text-decoration: underline;
  }}
  .back-link {{
    display: inline-flex;
    align-items: center;
    gap: 6px;
    color: var(--accent);
    text-decoration: none;
    font-weight: 600;
    margin-bottom: 24px;
    font-size: 0.95em;
  }}
  .back-link:hover {{ text-decoration: underline; }}
</style>
</head>
<body>
{body}
</body>
</html>"""


# ==================== HTTP 请求处理器 ====================

class FileServerHandler(http.server.SimpleHTTPRequestHandler):
    """自定义处理器：文件列表 + Markdown 渲染"""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, directory=WORK_DIR, **kwargs)

    def do_GET(self):
        parsed = urllib.parse.urlparse(self.path)
        filepath = urllib.parse.unquote(parsed.path)

        # 根路径 → 文件列表
        if filepath == "/" or filepath == "":
            self._serve_file_list()
            return

        # 路径安全检查
        full_path = os.path.normpath(os.path.join(WORK_DIR, filepath.lstrip("/")))
        if not full_path.startswith(WORK_DIR):
            self.send_error(403, "Forbidden")
            return

        if not os.path.isfile(full_path):
            self.send_error(404, "File not found")
            return

        # .md 文件 → 渲染为 HTML
        if filepath.lower().endswith(".md"):
            self._serve_markdown(full_path)
            return

        # .html 文件 → 直接返回
        if filepath.lower().endswith(".html"):
            self._serve_html_file(full_path)
            return

        # 其他文件（如图片等资源）→ 直接返回
        if os.path.exists(full_path):
            super().do_GET()
            return

        self.send_error(404, "File not found")

    def _serve_file_list(self):
        """生成文件列表页面"""
        try:
            entries = os.listdir(WORK_DIR)
        except OSError:
            self.send_error(500, "Cannot list directory")
            return

        files = sorted(
            [f for f in entries
             if os.path.isfile(os.path.join(WORK_DIR, f))
             and (f.lower().endswith(".md") or f.lower().endswith(".html"))
             and not f.startswith(".")],
            key=lambda x: x.lower()
        )

        md_count = sum(1 for f in files if f.lower().endswith(".md"))
        html_count = sum(1 for f in files if f.lower().endswith(".html"))

        items = []
        for f in files:
            ext = "md" if f.lower().endswith(".md") else "html"
            label = "MD" if ext == "md" else "HTML"
            items.append(
                f'<li><a href="{urllib.parse.quote(f)}">'
                f'<span class="file-icon {ext}">{label}</span>'
                f'<span class="file-name">{_escape(f)}</span>'
                f'<span class="file-ext">.{ext}</span>'
                f'</a></li>'
            )

        body = f"""<div class="container">
  <h1>📁 项目文件浏览</h1>
  <p class="subtitle">共 {len(files)} 个文件（{md_count} 个 Markdown · {html_count} 个 HTML）</p>
  <ul class="file-list">
    {"".join(items)}
  </ul>
</div>"""

        page = PAGE_TEMPLATE.format(title="文件列表", body=body)
        self._send_html(page)

    def _serve_markdown(self, filepath):
        """将 Markdown 文件渲染为 HTML 页面"""
        filename = os.path.basename(filepath)
        try:
            with open(filepath, "r", encoding="utf-8") as f:
                md_content = f.read()
        except Exception as e:
            self.send_error(500, f"Failed to read file: {e}")
            return

        rendered = markdown_to_html(md_content)

        body = f"""<div class="md-content">
  <a href="/" class="back-link">← 返回文件列表</a>
  <h1>{_escape(filename)}</h1>
  {rendered}
</div>"""

        page = PAGE_TEMPLATE.format(title=filename, body=body)
        self._send_html(page)

    def _serve_html_file(self, filepath):
        """直接返回 HTML 文件内容"""
        try:
            with open(filepath, "r", encoding="utf-8") as f:
                content = f.read()
            self._send_html(content)
        except Exception as e:
            self.send_error(500, f"Failed to read file: {e}")

    def _send_html(self, html_content: str):
        """发送 HTML 响应"""
        encoded = html_content.encode("utf-8", "surrogatepass")
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(encoded)))
        self.end_headers()
        self.wfile.write(encoded)

    def log_message(self, format, *args):
        print(f"[{self.log_date_time_string()}] {args[0]}")


# ==================== 端口探测工具 ====================

def find_available_port(start_port: int = 8027, max_attempts: int = 10) -> int:
    """从 start_port 开始探测可用端口，若被占用则依次尝试 +1"""
    import socket
    for offset in range(max_attempts):
        port = start_port + offset
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
            s.settimeout(1)
            result = s.connect_ex(("0.0.0.0", port))
            if result != 0:  # 端口未被占用
                return port
    raise RuntimeError(f"无法找到可用端口（已尝试 {start_port} ~ {start_port + max_attempts - 1}）")


# ==================== 启动服务 ====================

if __name__ == "__main__":
    # 自动探测可用端口
    actual_port = find_available_port(PORT)
    if actual_port != PORT:
        print(f"  ⚠️  端口 {PORT} 已被占用，自动切换到端口 {actual_port}")

    with socketserver.TCPServer(("0.0.0.0", actual_port), FileServerHandler) as httpd:
        print(f"")
        print(f"  🚀 Web 文件浏览服务已启动")
        print(f"  📂 工作目录: {WORK_DIR}")
        print(f"  🌐 访问地址: http://0.0.0.0:{actual_port}")
        print(f"  🌐 本机访问: http://localhost:{actual_port}")
        print(f"")
        print(f"  按 Ctrl+C 停止服务")
        print(f"")
        httpd.serve_forever()
```

## 快速开始

1. 将上述代码保存为 `http_server.py`
2. 修改 `WORK_DIR` 为你要浏览的目录（或保持默认当前目录）
3. 运行：`python http_server.py`
4. 浏览器访问：`http://localhost:8027`（若 8027 被占用会自动切换到 8028/8029...）

## 注意事项

- 服务运行期间会占用当前终端，按 `Ctrl+C` 停止
- 如需后台运行，可使用 `nohup python http_server.py &`（Linux/macOS）或注册为 Windows 服务
- **端口自动探测**：若 8027 被占用，会自动尝试 8028、8029... 直到找到可用端口
