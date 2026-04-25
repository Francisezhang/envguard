# QuickMD

**跨平台批量Markdown转换工具 — HTML、PDF、DOCX，模板支持**

[English](docs/README.md) | [中文](docs/README_CN.md)

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-macOS%20|%20Windows%20|%20Linux-lightgrey.svg)]()

## 快速开始

```bash
# 安装
pip install quickmd

# 转换为HTML（GitHub风格）
quickmd convert ~/docs --template github

# 实时预览模式
quickmd watch ~/blog --template default

# 导出PDF/DOCX
quickmd convert README.md --output pdf
```

## 功能特点

- 批量.md → HTML转换
- 3套内置模板：default、github、minimal
- 代码语法高亮
- 目录自动生成
- **PDF/DOCX导出**（Pro）
- **实时预览模式** — 编辑即见变化
- 跨平台：macOS、Windows、Linux

## 文档

- [完整文档 (English)](docs/README.md)
- [完整文档 (中文)](docs/README_CN.md)

## 许可证

MIT 许可证 — 免费使用、修改和分发。

---

**由 [Francisezhang](https://github.com/Francisezhang) 开发**