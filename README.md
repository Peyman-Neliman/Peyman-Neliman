<div align="center">

# Peyman Neliman

**Zero-dependency Python CLIs · MCP Diagnostics · Deterministic Local LLM Tooling**

[![PyPI Maintainer](https://img.shields.io/badge/PyPI-Maintainer-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/Peyman-Neliman/)
![Python 3.10–3.13](https://img.shields.io/badge/Python-3.10%20--%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Runtime%20Deps-0%20(stdlib--only)-2ea44f?style=flat-square)
![OIDC Trusted Publishing](https://img.shields.io/badge/Publishing-OIDC%20Trusted%20Publisher-6f42c1?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

### Published Packages (PyPI)

Every package below is **MIT-licensed**, **stdlib-only (`0` runtime dependencies)**, tested across `windows-latest` & `ubuntu-latest` (`Python 3.10–3.13`), checked with `mypy --strict`, `ruff`, and `pip-audit`, and published automatically via **GitHub Actions + PyPI OIDC Trusted Publishing** (no static API keys).

| Package | Version | CI | Summary | Install |
| :--- | :---: | :---: | :--- | :--- |
| **[`win-mcp-doctor`](https://github.com/Peyman-Neliman/win-mcp-doctor)** | [![PyPI](https://img.shields.io/pypi/v/win-mcp-doctor?style=flat-square)](https://pypi.org/project/win-mcp-doctor/) | [![CI](https://github.com/Peyman-Neliman/win-mcp-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/win-mcp-doctor/actions) | Read-only Windows diagnostics & SARIF linter for Model Context Protocol (MCP) configs and logs (`Google Antigravity` & `Claude Desktop`) | `pip install win-mcp-doctor` |
| **[`vram-sizer`](https://github.com/Peyman-Neliman/vram-sizer)** | [![PyPI](https://img.shields.io/pypi/v/vram-sizer?style=flat-square)](https://pypi.org/project/vram-sizer/) | [![CI](https://github.com/Peyman-Neliman/vram-sizer/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/vram-sizer/actions) | Deterministic CLI for estimating local LLM VRAM, KV-cache growth, and safe context headroom (`GGUF`, `FP16`, `Q8`, `Q4`) | `pip install vram-sizer` |

---

### Engineering Standards

- **Zero Runtime Bloat:** Pure Python standard library for fast installs, offline reproducibility, and minimal supply-chain surface.
- **Strict Quality Gates:** `mypy --strict`, `ruff check`, `ruff format --check`, `pip-audit`, and `>92%` pytest coverage on every release.
- **Hardened CI/CD:** 8-job OS/Python matrix, Node 24-native 40-char SHA-pinned GitHub Actions, least-privilege `permissions: {}` release workflows, and bit-for-bit SHA-256 verified artifacts.
- **Security by Design:** Read-only diagnostics, automated secret redaction, pre-commit secret scanning, and zero static PyPI tokens.

---

### Roadmap

- **`specdiff-audit`** — Deterministic diffing and auditing for technical specs and PDF tables (`Python CLI` & `GitHub Action`).
- **`lean-biz-ui`** — Zero-dependency RTL/LTR commercial UI components.

---

### Quick Install

```bash
pip install win-mcp-doctor vram-sizer
