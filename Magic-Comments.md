# Magic-Comments

PyTeXMK 支持在 LaTeX 主文件开头的前 50 行内使用“魔法注释”来指定编译参数，不需要额外写复杂配置。

魔法注释通常写在文件开头，例如：

```tex
% !TEX program = PdfLaTeX
% !TEX root = main
% !TEX outdir = output
% !TEX auxdir = auxfiles
```

---

## 📌 支持的注释

### 1. 指定编译引擎

```tex
% !TEX program = XeLaTeX
```

或

```tex
% !TEX program = PdfLaTeX
```

### 2. 指定主文件

```tex
% !TEX root = main
```

### 3. 指定输出目录

```tex
% !TEX outdir = Build
```

### 4. 指定辅助目录

```tex
% !TEX auxdir = Auxiliary
```

---

## 🧠 优先级规则

魔法注释的优先级通常低于命令行参数，高于默认配置。当命令行参数明确指定时，命令行值优先。

例如：

```bash
pytexmk -p main.tex
```

即使文件中写了：

```tex
% !TEX program = XeLaTeX
```

也还是会使用 PdfLaTeX。

---

## ⚠️ 注意事项

- 魔法注释仅对主文件有效
- 子文件中的注释不会被识别
- 需要保证注释写在文件前部，通常在前 50 行内

---

## ✅ 推荐写法

```tex
% !TEX program = XeLaTeX
% !TEX root = main
% !TEX outdir = Build
% !TEX auxdir = Auxiliary
```

这样可以让项目在未显式指定参数时，自动使用期望的编译方式。

---

## 📘 相关页面

- [Quick-Start](Quick-Start)
- [Configuration](Configuration)