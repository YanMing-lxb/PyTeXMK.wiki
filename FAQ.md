# FAQ

本页整理 PyTeXMK 常见问题与建议排查方式。

---

## Q1. 为什么编译失败？

常见原因包括：

- LaTeX 环境未安装
- 依赖工具未安装（如 biber / xindy）
- 主文件未正确识别
- TeX 文件编码不是 UTF-8
- 参考文献、索引等工具缺失

建议做法：
- 先执行 `pytexmk --verbose`
- 查看输出日志
- 确认主文件和输出目录配置正确

---

## Q2. 提示 “biber not found” 或 “xindy not found”

说明对应依赖未安装或不在 PATH 中。

解决方案：
- 安装对应工具
- 检查环境变量是否配置正确
- 在终端中执行：

```bash
biber --version
xindy --version
```

如果能正常输出版本号，说明环境已配置好。

---

## Q3. 为什么 PDF 无法预览？

可能原因：

- PDF 没有生成
- 文件已损坏
- 预览命令对应的程序不可用
- 输出目录配置不正确

可以尝试：

```bash
pytexmk -pv
```

或使用：

```bash
pytexmk -pr
```

执行 PDF 修复。

---

## Q4. PyTeXMK 只支持 UTF-8 编码？

是的，PyTeXMK 仅支持 UTF-8 编码的 TeX 文件。如果你的文件使用了其他编码格式，通常需要先转换为 UTF-8。

---

## Q5. 我的项目里有多个文档，该怎么建模？

推荐使用多子项目管理模式：

```bash
pytexmk -i
pytexmk -ls
pytexmk -s project-name main.tex
```

更多内容见：[Multi-Project-Management](Multi-Project-Management)

---

## Q6. 我想生成带修订版本 PDF 怎么做？

使用：

```bash
pytexmk -d old.tex new.tex
pytexmk -dc old.tex new.tex
```

其中 `-dc` 会在生成差异文件后自动编译并生成修订版 PDF。

---

## Q7. Windows 下出现 make / 构建失败怎么办？

通常是环境中缺少 `make` 或构建依赖没有正确配置。建议参考仓库里的 Windows 文档说明。

---

## Q8. 如何查看完整命令帮助？

```bash
pytexmk --help
```

如果想看更详细信息：

```bash
pytexmk --verbose
```

---

## 📘 相关页面

- [Installation](Installation)
- [Quick-Start](Quick-Start)
- [Configuration](Configuration)
- [Developer-Guide](Developer-Guide)