# Hi, I'm wiss02 👋

**Open-Source Developer · AI Agent Tooling · Security Guardrails · Lightweight Android**

I build fast, **zero-dependency** open-source tools for AI coding agents (**Codex**, **Claude Code**, **Cursor**, **Gemini CLI**), LLM engineering, and low-resource Android development.

---

### AI & Developer Tooling Suite (Zero Dependencies · MIT)

| Project | What It Does | Stack | CI |
| :--- | :--- | :--- | :---: |
| **[repo-xray](https://github.com/wiss02/repo-xray)** | Instant repository X-ray: token-efficient `REPO_MAP.md` + Mermaid AST graphs for Codex/AI agents, secret scanner, and offline HTML dashboards. | Python 3 | [![CI](https://github.com/wiss02/repo-xray/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/repo-xray/actions/workflows/ci.yml) |
| **[prompt-shield](https://github.com/wiss02/prompt-shield)** | Offline AI security guardrail: detects prompt injection, invisible Unicode steganography, dangerous agent shell commands (`guard-cmd`), and redacts secrets/PII. | Python 3 | [![CI](https://github.com/wiss02/prompt-shield/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/prompt-shield/actions/workflows/ci.yml) |
| **[token-budget](https://github.com/wiss02/token-budget)** | Local LLM token estimator, multi-model cost comparator (Gemini, GPT/Codex, Claude, DeepSeek, Groq), context-hog detector, and `.aiignore` generator. | Python 3 | [![CI](https://github.com/wiss02/token-budget/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/token-budget/actions/workflows/ci.yml) |
| **[mcp-lite-kit](https://github.com/wiss02/mcp-lite-kit)** | Pure-Python Model Context Protocol (MCP) JSON-RPC 2.0 stdio server framework, 1-command scaffolder, and automated protocol validator. | Python 3 | [![CI](https://github.com/wiss02/mcp-lite-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/mcp-lite-kit/actions/workflows/ci.yml) |
| **[eval-lite](https://github.com/wiss02/eval-lite)** | Local LLM prompt evaluation & A/B benchmark CLI for Gemini, Groq, OpenRouter, OpenAI, and Ollama with offline HTML comparison reports. | Python 3 | [![CI](https://github.com/wiss02/eval-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/eval-lite/actions/workflows/ci.yml) |
| **[android-agent-skills](https://github.com/wiss02/android-agent-skills)** | 6 production-ready Android Agent Skills & static auditor CLI for Codex, Claude Code, Cursor, and Gemini CLI (Kotlin 2.0, Compose, Low-RAM, Cloud APK CI). | Python · Kotlin | [![CI](https://github.com/wiss02/android-agent-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/wiss02/android-agent-skills/actions/workflows/ci.yml) |

---

### Engineering Principles

- **Zero runtime bloat:** Every CLI ships with Python 3.10+ stdlib only — runs anywhere, including CI containers and mobile/ARM64 devices.
- **Offline-first & privacy-respecting:** No telemetry, no mandatory API keys, deterministic tests on every commit.
- **Built for AI agents & humans alike:** Clean `--json` outputs, predictable exit codes, and compact Markdown/HTML reports.

---

> Issues, PRs, and feedback are always welcome across all repositories!
