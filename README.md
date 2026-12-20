<div align="center">

# Peyman Neliman

**Zero-dependency Python CLIs · MCP Diagnostics · Deterministic Local LLM & DevSecOps Tooling**

[![Portfolio](https://img.shields.io/badge/Portfolio-peyman--neliman.github.io-39c5cf?style=flat-square&logo=githubpages&logoColor=white)](https://peyman-neliman.github.io/)
[![PyPI Maintainer](https://img.shields.io/badge/PyPI-7%20Live%20Packages-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/PeymaNR91/)
![Python 3.10–3.13](https://img.shields.io/badge/Python-3.10%20--%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Runtime%20Deps-0%20(stdlib--only)-2ea44f?style=flat-square)
![OIDC Trusted Publishing](https://img.shields.io/badge/Publishing-OIDC%20Trusted%20Publisher-6f42c1?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

### Published Python Packages (PyPI — 7 Live CLIs)

Every package below is **MIT-licensed**, **stdlib-only (`0` runtime dependencies)**, tested across `windows-latest` & `ubuntu-latest` (`Python 3.10–3.13`), verified with `mypy --strict`, `ruff`, `pip-audit`, and secret-redaction canaries, and published automatically via **GitHub Actions + PyPI OIDC Trusted Publishing** (zero static API keys).

| Package | Version | CI | Summary | Install |
| :--- | :---: | :---: | :--- | :--- |
| **[`win-mcp-doctor`](https://github.com/Peyman-Neliman/win-mcp-doctor)** | [![PyPI](https://img.shields.io/pypi/v/win-mcp-doctor?style=flat-square)](https://pypi.org/project/win-mcp-doctor/) | [![CI](https://github.com/Peyman-Neliman/win-mcp-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/win-mcp-doctor/actions) | Read-only Windows diagnostics & SARIF linter for Model Context Protocol (MCP) configs, shims, WSL wrappers, and logs (`Google Antigravity` & `Claude Desktop`) | `pip install win-mcp-doctor` |
| **[`vram-sizer`](https://github.com/Peyman-Neliman/vram-sizer)** | [![PyPI](https://img.shields.io/pypi/v/vram-sizer?style=flat-square)](https://pypi.org/project/vram-sizer/) | [![CI](https://github.com/Peyman-Neliman/vram-sizer/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/vram-sizer/actions) | Deterministic offline CLI estimating local LLM VRAM, GQA/MHA KV-cache growth, and exact `max_safe_context` across 13 open-weight presets (`FP16`/`Q8`/`Q4`) | `pip install vram-sizer` |
| **[`mcp-schema-budget`](https://github.com/Peyman-Neliman/mcp-schema-budget)** | [![PyPI](https://img.shields.io/pypi/v/mcp-schema-budget?style=flat-square)](https://pypi.org/project/mcp-schema-budget/) | [![CI](https://github.com/Peyman-Neliman/mcp-schema-budget/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/mcp-schema-budget/actions) | Offline, read-only CLI auditing MCP `tools/list` JSON and server configs for tool-schema token bloat, verbose descriptions, and context budget thresholds | `pip install mcp-schema-budget` |
| **[`json-trunc-heal`](https://github.com/Peyman-Neliman/json-trunc-heal)** | [![PyPI](https://img.shields.io/pypi/v/json-trunc-heal?style=flat-square)](https://pypi.org/project/json-trunc-heal/) | [![CI](https://github.com/Peyman-Neliman/json-trunc-heal/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/json-trunc-heal/actions) | Deterministic CLI & library repairing truncated or markdown-fenced LLM JSON outputs (unclosed brackets/quotes, trailing commas, comments) with structured repair reports | `pip install json-trunc-heal` |
| **[`dotenv-drift-audit`](https://github.com/Peyman-Neliman/dotenv-drift-audit)** | [![PyPI](https://img.shields.io/pypi/v/dotenv-drift-audit?style=flat-square)](https://pypi.org/project/dotenv-drift-audit/) | [![CI](https://github.com/Peyman-Neliman/dotenv-drift-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/dotenv-drift-audit/actions) | Zero-leak, read-only CLI comparing `.env`, `.env.example`, and GitHub Actions workflows for missing, extra, or type-mismatched variables without ever printing secret values | `pip install dotenv-drift-audit` |
| **[`rulesmd-lint`](https://github.com/Peyman-Neliman/rulesmd-lint)** | [![PyPI](https://img.shields.io/pypi/v/rulesmd-lint?style=flat-square)](https://pypi.org/project/rulesmd-lint/) | [![CI](https://github.com/Peyman-Neliman/rulesmd-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/rulesmd-lint/actions) | Read-only linter for coding-agent rule files (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `copilot-instructions.md`) checking token budgets, broken local links, and conflicts | `pip install rulesmd-lint` |
| **[`specdiff-audit`](https://github.com/Peyman-Neliman/specdiff-audit)** | [![PyPI](https://img.shields.io/pypi/v/specdiff-audit?style=flat-square)](https://pypi.org/project/specdiff-audit/) | [![CI](https://github.com/Peyman-Neliman/specdiff-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/specdiff-audit/actions) | Deterministic CLI comparing two versions of JSON, CSV, Markdown tables, or key-value specs with numeric tolerances and audit-ready `table`/`json`/`md`/`sarif` diff reports | `pip install specdiff-audit` |

---

### Terminal Demos (10s Verbatim CLI Captures)

<details open>
<summary><strong>MCP & Local LLM Tooling</strong> (<code>win-mcp-doctor</code> · <code>vram-sizer</code> · <code>mcp-schema-budget</code>)</summary>

<br>

**`win-mcp-doctor`** — Windows MCP config & secret-redacting SARIF linter
![win-mcp-doctor terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/win-mcp-doctor/main/examples/demo.gif)

**`vram-sizer`** — Offline LLM VRAM, KV-cache & `max_safe_context` estimator
![vram-sizer terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/vram-sizer/main/examples/demo.gif)

**`mcp-schema-budget`** — Offline MCP tool-schema token bloat & budget auditor
![mcp-schema-budget terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/mcp-schema-budget/main/examples/demo.gif)

</details>

<details>
<summary><strong>LLM Output Repair, DevSecOps & Spec Auditing</strong> (<code>json-trunc-heal</code> · <code>dotenv-drift-audit</code> · <code>rulesmd-lint</code> · <code>specdiff-audit</code>)</summary>

<br>

**`json-trunc-heal`** — Truncated & markdown-fenced LLM JSON repair CLI
![json-trunc-heal terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/json-trunc-heal/main/examples/demo.gif)

**`dotenv-drift-audit`** — Zero-leak `.env` & CI workflow drift auditor
![dotenv-drift-audit terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/dotenv-drift-audit/main/examples/demo.gif)

**`rulesmd-lint`** — Coding-agent rule file (`AGENTS.md`/`CLAUDE.md`/`.cursorrules`) linter
![rulesmd-lint terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/rulesmd-lint/main/examples/demo.gif)

**`specdiff-audit`** — Deterministic JSON/CSV/Markdown spec diff CLI
![specdiff-audit terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/specdiff-audit/main/examples/demo.gif)

</details>

---

### Engineering Standards

- **Zero Runtime Bloat:** Pure Python standard library (`>=3.10`) for fast installs, offline reproducibility, and minimal supply-chain surface.
- **Strict Quality Gates:** `mypy --strict`, `ruff check`, `ruff format --check`, `pip-audit`, and `>93%` branch pytest coverage on every release.
- **Hardened CI/CD:** 8-job OS/Python matrix (`windows-latest` & `ubuntu-latest`, Python `3.10`–`3.13`), Node 24-native 40-char SHA-pinned GitHub Actions, least-privilege `permissions: {}` release workflows, and bit-for-bit SHA-256 verified artifacts.
- **Security by Design:** Read-only by default, automated secret & home-path redaction with canary non-leak tests, Private Vulnerability Reporting, Secret Scanning + Push Protection, and zero static PyPI tokens.

---

### Coming Next

- **`lean-biz-ui`** — Zero-dependency accessible RTL/LTR commerce and document UI blocks (`HTML5` / `CSS3` / `npm`).
- **`reelcut-spec`** — Declarative JSON-spec vertical comparison video CLI with FFmpeg (`Python` / `PyPI`).

---

### Quick Install

```bash
pip install win-mcp-doctor vram-sizer mcp-schema-budget json-trunc-heal dotenv-drift-audit rulesmd-lint specdiff-audit
```
