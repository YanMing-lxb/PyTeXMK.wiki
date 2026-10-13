# Installation

本页介绍 PyTeXMK 的安装方式、环境要求与常见依赖说明。

## ✅ 环境要求

PyTeXMK 需要以下基础环境：

- Python 3.14+
- LaTeX 发行版
  - Windows: MiKTeX 或 TeX Live
  - macOS: MacTeX 或 BasicTeX
  - Linux: TeX Live
- 可选工具（按需安装）
  - biber
  - xindy
  - latexdiff

> 说明：PyTeXMK 本身并不提供 LaTeX 编译器，它依赖系统中已经安装好的 LaTeX 环境。

---

## 📦 安装方式

### 方式 1：使用 pip

```bash
pip install pytexmk
```

### 方式 2：使用 uv（推荐）

```bash
uv add pytexmk
```

### 方式 3：Windows winget

```powershell
winget install --id YanMing-lxb.PyTeXMK
```

---

## 🔄 升级

```bash
# pip
pip install --upgrade pytexmk

# uv
uv add pytexmk@latest

# winget
winget upgrade --id YanMing-lxb.PyTeXMK
```

---

## 🧰 可选依赖说明

### biber
适用于 biblatex 文献处理。

```bash
biber main
```

### xindy
适用于 glossaries / 术语表处理。

### latexdiff
适用于 LaTeX 差异对比和修订版本生成。

---

## 🧪 验证安装

执行：

```bash
pytexmk --help
```

如果能看到帮助信息，就说明安装成功。

如果你还想查看版本号：

```bash
pytexmk --version
```

---

## ⚠️ 常见安装问题

### 1. Python 版本过低
PyTeXMK 要求 Python 3.14+。请升级 Python 后再安装。

### 2. LaTeX 没有安装
运行以下命令检查是否可用：

```bash
xelatex --version
pdflatex --version
lualatex --version
```

### 3. 命令找不到
如果 `pytexmk` 命令不可用，通常是：
- Python 环境没有激活
- PATH 没正确配置
- 需要重开终端

---

## 📘 下一步

- [Quick-Start](Quick-Start)
- [Configuration](Configuration)
- [FAQ](FAQ)