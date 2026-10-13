# Quick-Start

本页介绍 PyTeXMK 的最短使用路径，帮助你快速开始编译 LaTeX 文档。

## ✅ 基础用法

在 LaTeX 项目根目录中执行：

```bash
pytexmk
```

如果当前目录中存在 `main.tex`，则默认会使用它作为主文件；如果没有 `main.tex`，PyTeXMK 会尝试自动识别主文件。

---

## 🔧 指定主文件

```bash
pytexmk main.tex
```

如果你的主文件不是 `main.tex`，可以直接传入文件名。

---

## 🧩 选择编译引擎

### 使用 PdfLaTeX

```bash
pytexmk -p main.tex
```

### 使用 XeLaTeX（默认）

```bash
pytexmk -x main.tex
```

### 使用 LuaLaTeX

```bash
pytexmk -l main.tex
```

---

## 👀 预览 PDF

```bash
pytexmk main.tex -pv
```

这个命令会在编译结束后尝试打开 PDF，方便你快速检查输出结果。

---

## 🧹 清理辅助文件

### 仅清理本项目辅助文件

```bash
pytexmk -c
```

### 清理更多内容（包含输出和辅助文件）

```bash
pytexmk -C
```

---

## 🧪 生成差异 PDF

```bash
pytexmk -d old.tex new.tex
```

生成差异 TeX文件：

```bash
pytexmk -dc old.tex new.tex
```

这个命令会生成带修订标记的PDF版本。

---

## 📋 识别主文件的方式

PyTeXMK 会按优先级自动识别主文件，通常顺序为：

1. 命令行显式指定
2. 当前目录中唯一的 `.tex` 文件
3. `% !TEX root` 魔法注释
4. 扫描 `\documentclass` / `\begin{document}`
5. 默认回退到 `main.tex`

---

## 🧠 魔法注释示例

```tex
% !TEX program = PdfLaTeX
% !TEX root = main
% !TEX outdir = output
% !TEX auxdir = auxfiles
```

更多内容见：[Magic-Comments](Magic-Comments)

---

## 📘 下一步

- [Configuration](Configuration)
- [Multi-Project-Management](Multi-Project-Management)
- [FAQ](FAQ)