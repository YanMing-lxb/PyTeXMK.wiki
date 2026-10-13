# Configuration

PyTeXMK 支持两级配置文件，允许你在全局和项目中设置编译参数。

## 🔧 配置文件类型

### 1. 用户级配置
- Windows: `C:\Users\<用户名>\.pytexmkrc`
- Linux/macOS: `~/.pytexmkrc`

### 2. 项目级配置
- 当前项目目录下：`.pytexmkrc`

优先级顺序：

```text
项目级配置 > 用户级配置 > 内置默认值
```

---

## 🏗️ 生成配置模板

### 生成项目级配置

```bash
pytexmk -i
```

### 生成用户级配置

```bash
pytexmk -iu
```

### 强制覆盖

```bash
pytexmk -i -f
```

---

## 📝 配置文件格式

配置文件采用 TOML 格式，示例：

```toml
[pytexmk]
program = "XeLaTeX"
main_file = "main.tex"
outdir = "Build"
auxdir = "Auxiliary"
quiet = true
```

具体配置项会随版本不同而变化，推荐直接使用 `pytexmk -i` 生成模板作为参考。

---

## ⚙️ 常用配置项

以下是常见配置思路：

- `program`：编译引擎（XeLaTeX / PdfLaTeX / LuaLaTeX）
- `main_file`：主文件
- `outdir`：输出目录
- `auxdir`：辅助文件目录
- `quiet`：是否安静模式
- `pdf_preview`：是否编译后自动预览 PDF

---

## 🧩 默认行为

PyTeXMK 默认行为通常为：

- 编译程序：XeLaTeX
- 主文件：main.tex
- 输出目录：Build
- 辂助目录：Auxiliary
- 编译模式：batch / quiet

---

## 💡 配置建议

- 通常建议将项目级配置放在仓库根目录，保证不同人的环境一致
- 如果多个项目共享同一套编译习惯，可以用用户级配置
- 对于团队协作，建议大家统一使用项目配置文件

---

## 📘 相关页面

- [Quick-Start](Quick-Start)
- [Multi-Project-Management](Multi-Project-Management)
- [Magic-Comments](Magic-Comments)