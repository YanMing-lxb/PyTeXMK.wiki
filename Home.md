# PyTeXMK

LaTeX 辅助编译命令行工具，灵感来自 latexmk，适合论文、报告、书籍等 LaTeX 项目的自动编译与辅助管理。

## ✨ 项目简介

PyTeXMK 是一个面向 LaTeX 项目的 Python 命令行工具，目标是让 LaTeX 编译过程更少手动干预、更稳定、更智能。它会自动检测项目状态，判断是否需要重新编译，并在必要时调用参考文献、索引、术语表等工具进行后处理。

它适用于：
- 学术论文、毕业论文、报告
- 多章节/多子项目 LaTeX 文档
- 需要自动清理辅助文件、差异对比、预览 PDF 的工作流

## 🚀 核心功能

- 多引擎支持：XeLaTeX / PdfLaTeX / LuaLaTeX
- 智能编译轮次检测：自动识别交叉引用、目录、参考文献等是否已收敛
- 自动处理参考文献与索引：bibtex / biber / makeindex / xindy / glossaries
- 智能清理辅助文件
- 日志解析与错误定位
- 支持 LaTeXDiff：生成带修订标记的差异 PDF
- 支持 PDF 修复与 PDF 预览
- 支持多子项目管理
- 支持用户级和项目级配置文件
- 可在不同平台上使用（Windows / macOS / Linux）

## 📦 安装

```bash
pip install pytexmk
```

或使用 uv：

```bash
uv add pytexmk
```

Windows 用户也可以：

```powershell
winget install --id YanMing-lxb.PyTeXMK
```

更多内容请见：[Installation](Installation)

## ⚡ 快速开始

在 LaTeX 项目根目录执行：

```bash
# 默认编译（XeLaTeX）
pytexmk

# 指定主文件
pytexmk main.tex

# 使用 PdfLaTeX
pytexmk -p main.tex

# 编译并预览 PDF
pytexmk main.tex -pv

# 清理辅助文件
pytexmk -c
```

更多内容请见：[Quick-Start](Quick-Start)

## 📚 文档导航

- [Installation](Installation)
- [Quick-Start](Quick-Start)
- [Configuration](Configuration)
- [Multi-Project-Management](Multi-Project-Management)
- [Magic-Comments](Magic-Comments)
- [FAQ](FAQ)
- [Developer-Guide](Developer-Guide)

## 🧭 常见场景

### 1. 论文编译
```bash
pytexmk main.tex
```

### 2. 预览 PDF
```bash
pytexmk main.tex -pv
```

### 3. 清理辅助文件
```bash
pytexmk -c
```

### 4. 多子项目
```bash
pytexmk -i
pytexmk -ls
pytexmk -s 论文 main.tex
```

### 5. 生成差异 PDF
```bash
pytexmk -d old.tex new.tex
pytexmk -dc old.tex new.tex
```

## 🧪 FAQ

常见问题包括：
- 编译失败该如何排查
- biber / xindy 未安装怎么办
- 为什么只能支持 UTF-8
- Windows 下 make / 构建脚本有何注意事项

更多内容请见：[FAQ](FAQ)

## 🤝 参与贡献

欢迎提交 Issue 和 Pull Request。

- 遇到 bug：请提供最小复现步骤和日志
- 提建议：欢迎在 Issues 中讨论
- 参与开发：请查看 [Developer-Guide](Developer-Guide)

## 🔗 相关链接

- GitHub 仓库: https://github.com/YanMing-lxb/PyTeXMK
- PyPI: https://pypi.org/project/pytexmk/
- Issues: https://github.com/YanMing-lxb/PyTeXMK/issues

---

如果这个项目对你有帮助，欢迎给它一个 Star！