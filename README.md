# QuickMD

**Cross-platform batch Markdown conversion — HTML, PDF, DOCX with templates**

[English](docs/README.md) | [中文](docs/README_CN.md)

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-macOS%20|%20Windows%20|%20Linux-lightgrey.svg)]()

## Quick Start

```bash
# Install
pip install quickmd

# Convert to HTML (GitHub style)
quickmd convert ~/docs --template github

# Live preview mode
quickmd watch ~/blog --template default

# Export to PDF/DOCX
quickmd convert README.md --output pdf
```

## Features

- Batch .md → HTML conversion
- 3 built-in templates: default, github, minimal
- Code syntax highlighting
- Table of Contents generation
- **PDF/DOCX export** (Pro)
- **Live preview mode** — edit and see changes instantly
- Cross-platform: macOS, Windows, Linux

## Documentation

- [Full Documentation (English)](docs/README.md)
- [完整文档 (中文)](docs/README_CN.md)

## License

MIT License — Free to use, modify, and distribute.

---

**Made by [Francisezhang](https://github.com/Francisezhang)**