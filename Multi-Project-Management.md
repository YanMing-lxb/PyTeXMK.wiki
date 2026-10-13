# Multi-Project-Management

PyTeXMK 支持在一个母项目中管理多个独立子项目，每个子项目可以有自己的主文件、输出目录和辅助目录。

这个功能非常适合：
- 多篇论文/报告共享一个仓库
- 多章节或多文档工程
- 大型论文项目的目录拆分

---

## 🧭 典型工作流

### 1. 生成根配置

```bash
pytexmk -i
```

### 2. 扫描子项目

```bash
pytexmk -ls
```

这个命令会扫描项目目录下的子项目并展示它们的清单，也会同步更新配置。

### 3. 编译指定子项目

```bash
pytexmk -s 论文 main.tex
```

例如：

```bash
pytexmk -s thesis main.tex
```

---

## 🏗️ 设计思路

PyTeXMK 会在目录中识别多个相互独立的 LaTeX 项目，并在需要时对它们逐个处理。默认情况下它会保持各子项目的独立输出目录，不相互污染。

---

## 📁 一个典型目录结构

```text
project/
├── .pytexmkrc
├── thesis/
│   ├── main.tex
│   ├── Build/
│   └── Auxiliary/
├── paper/
│   ├── main.tex
│   ├── Build/
│   └── Auxiliary/
├── report/
│   ├── main.tex
│   ├── Build/
│   └── Auxiliary/
└── ...
```

---

## ⚙️ 常用命令

```bash
# 扫描并列出子项目
pytexmk -ls

# 选择某个子项目
pytexmk -s <subproject-name>

# 编译指定子项目中的主文件
pytexmk -s <subproject-name> main.tex
```

---

## 🧠 使用建议

- 如果你的文档互相独立，建议拆成多个子项目
- 让每个子项目有自己的主文件和输出目录，降低耦合
- 配置文件使用项目级 `.pytexmkrc` 最稳定

---

## 📘 相关页面

- [Configuration](Configuration)
- [Quick-Start](Quick-Start)
- [Magic-Comments](Magic-Comments)