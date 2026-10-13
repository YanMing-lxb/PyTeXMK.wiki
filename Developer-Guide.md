# Developer-Guide

本页适合想参与 PyTeXMK 开发、调试或提交改动的开发者。

---

## ✅ 开发环境要求

- Python 3.14+
- uv（推荐）
- Git
- LaTeX 环境

---

## 🔧 初始化开发环境

```bash
git clone https://github.com/YanMing-lxb/PyTeXMK.git
cd PyTeXMK
uv sync --all-extras --dev
uv run pytexmk --help
```

---

## 🧪 运行测试

如果项目中提供了测试脚本和依赖，可以使用：

```bash
uv run pytest
```

也可以结合 `--verbose` 查看详细输出。

---

## 🧹 代码检查

```bash
uv run ruff check src/
uv run ruff format src/
```

---

## 🏗️ 构建分发包

```bash
uv build
```

---

## 🧩 构建可执行程序

```bash
make icon
make build
make clean
```

---

## 🌍 国际化工作流

```bash
make lang-add
make lang-update
make lang-mo
make lang-poup
```

---

## 📝 贡献建议

- 提交前先确保功能说明清晰
- 提供最小复现步骤和日志
- 尽量保持单一功能改动
- 对于非小改动，建议先开启 Issue 讨论

---

## 🤝 提交 PR

推荐流程：

1. Fork 项目
2. 创建功能分支
3. 提交改动
4. 运行必要检查
5. 提交 PR

---

## 🔗 相关页面

- [Installation](Installation)
- [Quick-Start](Quick-Start)
- [FAQ](FAQ)