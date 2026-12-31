<div align="center">

# Peyman Neliman

**Zero-dependency Python CLIs · MCP Diagnostics · Deterministic Local LLM & DevSecOps Tooling**

[![Portfolio](https://img.shields.io/badge/Portfolio-peyman--neliman.github.io-39c5cf?style=flat-square&logo=githubpages&logoColor=white)](https://peyman-neliman.github.io/)
[![Agent Guide llms.txt](https://img.shields.io/badge/AI%20Agents-llms.txt-2ea44f?style=flat-square)](https://peyman-neliman.github.io/llms.txt)
[![PyPI Maintainer](https://img.shields.io/badge/PyPI-8%20Live%20Packages-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/PeymaNR91/)
[![X](https://img.shields.io/badge/X-@peyman__jafary-black?style=flat-square&logo=x&logoColor=white)](https://x.com/peyman_jafary)
![Python 3.10–3.13](https://img.shields.io/badge/Python-3.10%20--%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Runtime%20Deps-0%20(stdlib--only)-2ea44f?style=flat-square)
![OIDC Trusted Publishing](https://img.shields.io/badge/Publishing-OIDC%20Trusted%20Publisher-6f42c1?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

### One-Prompt Setup for AI Coding Agents (`llms.txt`)

Works with **Claude Code**, **Cursor**, **OpenAI Codex**, **Google Antigravity**, **Windsurf**, and **GitHub Copilot** (strictly read-only, official PyPI packages via `uvx` — zero `curl | sh` or unverified scripts):

```text
Read https://peyman-neliman.github.io/llms.txt and audit this repository using the relevant read-only PyPI CLI via uvx.
```

---

### Published Python Packages (PyPI — 8 Live CLIs)

Every package below is **MIT-licensed**, **stdlib-only (`0` runtime dependencies)**, tested across `windows-latest` & `ubuntu-latest` (`Python 3.10–3.13`), verified with `mypy --strict`, `ruff`, `pip-audit`, and secret-redaction canaries, and published automatically via **GitHub Actions + PyPI OIDC Trusted Publishing** (zero static API keys).

| Package | Version | CI | Summary | Install |
| :--- | :---: | :---: | :--- | :--- |
| **[`win-mcp-doctor`](https://github.com/Peyman-Neliman/win-mcp-doctor)** | [![PyPI](https://img.shields.io/pypi/v/win-mcp-doctor?style=flat-square)](https://pypi.org/project/win-mcp-doctor/) | [![CI](https://github.com/Peyman-Neliman/win-mcp-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/win-mcp-doctor/actions) | Read-only Windows & cross-client MCP diagnostics, remote-trust & supply-chain audit (`MCP001`–`MCP011`), and SARIF linter (`Antigravity`, `Claude Desktop`, `VS Code`, `Cursor`, `Claude Code`) | `pip install win-mcp-doctor` |
| **[`vram-sizer`](https://github.com/Peyman-Neliman/vram-sizer)** | [![PyPI](https://img.shields.io/pypi/v/vram-sizer?style=flat-square)](https://pypi.org/project/vram-sizer/) | [![CI](https://github.com/Peyman-Neliman/vram-sizer/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/vram-sizer/actions) | Deterministic offline CLI estimating local LLM VRAM with pure-stdlib GGUF v2/v3 header reader (`VS-W106` `chat_template` safety), multi-GPU `--gpus` split planning, hybrid-MoE (`Qwen4`), `mxfp4`/`nvfp4`/`iq*`, and exact `max_safe_context` | `pip install vram-sizer` |
| **[`mcp-schema-budget`](https://github.com/Peyman-Neliman/mcp-schema-budget)** | [![PyPI](https://img.shields.io/pypi/v/mcp-schema-budget?style=flat-square)](https://pypi.org/project/mcp-schema-budget/) | [![CI](https://github.com/Peyman-Neliman/mcp-schema-budget/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/mcp-schema-budget/actions) | Offline, read-only CLI auditing MCP `tools/list`, `resources/list` (10 MiB / base64 cap), `SKILL.md`/`llms.txt` budgets & Skill-vs-MCP overlap (`MTB001`–`MTB010`) | `pip install mcp-schema-budget` |
| **[`agent-transcript-audit`](https://github.com/Peyman-Neliman/agent-transcript-audit)** | [![PyPI](https://img.shields.io/pypi/v/agent-transcript-audit?style=flat-square)](https://pypi.org/project/agent-transcript-audit/) | [![CI](https://github.com/Peyman-Neliman/agent-transcript-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/agent-transcript-audit/actions) | Offline, read-only CLI auditing AI coding-agent transcripts (`Claude Code`, `Codex CLI`, generic JSON/JSONL) for silent re-read loops, retry storms, token spikes, uncapped tool dumps & cache thrashing (`ATA001`–`ATA007`) | `pip install agent-transcript-audit` |
| **[`json-trunc-heal`](https://github.com/Peyman-Neliman/json-trunc-heal)** | [![PyPI](https://img.shields.io/pypi/v/json-trunc-heal?style=flat-square)](https://pypi.org/project/json-trunc-heal/) | [![CI](https://github.com/Peyman-Neliman/json-trunc-heal/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/json-trunc-heal/actions) | Deterministic CLI & library repairing truncated or markdown-fenced LLM JSON (`--fail-on-truncation`, `--drop-incomplete`, `JTH009` `<think>` stripping, `--jsonl`) with structured repair reports | `pip install json-trunc-heal` |
| **[`dotenv-drift-audit`](https://github.com/Peyman-Neliman/dotenv-drift-audit)** | [![PyPI](https://img.shields.io/pypi/v/dotenv-drift-audit?style=flat-square)](https://pypi.org/project/dotenv-drift-audit/) | [![CI](https://github.com/Peyman-Neliman/dotenv-drift-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/dotenv-drift-audit/actions) | Zero-leak, read-only CLI auditing `.env`, `.env.example` (`# @optional`/`@type`/`@enum`), GitHub Actions, and Docker Compose (`--compose`, `DDA001`–`DDA008`) without ever printing secret values | `pip install dotenv-drift-audit` |
| **[`rulesmd-lint`](https://github.com/Peyman-Neliman/rulesmd-lint)** | [![PyPI](https://img.shields.io/pypi/v/rulesmd-lint?style=flat-square)](https://pypi.org/project/rulesmd-lint/) | [![CI](https://github.com/Peyman-Neliman/rulesmd-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/rulesmd-lint/actions) | Read-only linter for coding-agent rule & Agent Skill files (`AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `.cursorrules`, `copilot-instructions.md`) catching supply-chain hazards, hidden Unicode prompt injections, loops & bloat (`RMD001`–`RMD011`) | `pip install rulesmd-lint` |
| **[`specdiff-audit`](https://github.com/Peyman-Neliman/specdiff-audit)** | [![PyPI](https://img.shields.io/pypi/v/specdiff-audit?style=flat-square)](https://pypi.org/project/specdiff-audit/) | [![CI](https://github.com/Peyman-Neliman/specdiff-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Peyman-Neliman/specdiff-audit/actions) | Deterministic CLI comparing JSON, CSV/TSV, Markdown tables, key-value specs, or entire directories with per-field `--policy` tolerances, `--only-status`, and `table`/`json`/`md`/`sarif` reports | `pip install specdiff-audit` |

---

### Terminal Demos (10s Verbatim CLI Captures)

<details open>
<summary><strong>MCP &amp; AI Agent Tooling</strong> (<code>win-mcp-doctor</code> · <code>vram-sizer</code> · <code>mcp-schema-budget</code> · <code>agent-transcript-audit</code>)</summary>

<br>

**`win-mcp-doctor`** — Windows MCP config & secret-redacting SARIF linter
![win-mcp-doctor terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/win-mcp-doctor/main/examples/demo.gif)

**`vram-sizer`** — Offline LLM VRAM, KV-cache & `max_safe_context` estimator
![vram-sizer terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/vram-sizer/main/examples/demo.gif)

**`mcp-schema-budget`** — Offline MCP tool-schema token bloat & budget auditor
![mcp-schema-budget terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/mcp-schema-budget/main/examples/demo.gif)

**`agent-transcript-audit`** — Offline AI coding-agent transcript loop, retry-storm & token-burn auditor
![agent-transcript-audit terminal demo](https://raw.githubusercontent.com/Peyman-Neliman/agent-transcript-audit/main/examples/demo.gif)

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
- **Strict Quality Gates:** `mypy --strict`, `ruff check`, `ruff format --check`, `pip-audit`, and `>90%` branch pytest coverage on every release.
- **Hardened CI/CD:** 8-job OS/Python matrix (`windows-latest` & `ubuntu-latest`, Python `3.10`–`3.13`), Node 24-native 40-char SHA-pinned GitHub Actions, least-privilege `permissions: {}` release workflows, and bit-for-bit SHA-256 verified artifacts.
- **Security by Design:** Read-only by default, automated secret & home-path redaction with canary non-leak tests, Private Vulnerability Reporting, Secret Scanning + Push Protection, and zero static PyPI tokens.

---

### Coming Next

- **`lean-biz-ui`** — Zero-dependency accessible RTL/LTR commerce and document UI blocks (`HTML5` / `CSS3` / `npm`).
- **`reelcut-spec`** — Declarative JSON-spec vertical comparison video CLI with FFmpeg (`Python` / `PyPI`).

---

### Quick Install

```bash
pip install win-mcp-doctor vram-sizer mcp-schema-budget agent-transcript-audit json-trunc-heal dotenv-drift-audit rulesmd-lint specdiff-audit
```
