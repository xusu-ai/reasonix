<p align="center">
  <img src="docs/logo.svg" alt="Reasonix" width="640"/>
</p>

<p align="center">
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="https://esengine.github.io/DeepSeek-Reasonix/">Website</a>
  &nbsp;·&nbsp;
  <a href="./docs/ARCHITECTURE.md">Architecture</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/reasonix"><img src="https://img.shields.io/npm/v/reasonix.svg?style=flat-square&color=cb3837&labelColor=161b22&logo=npm&logoColor=white" alt="npm version"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/npm/l/reasonix.svg?style=flat-square&color=8b949e&labelColor=161b22" alt="license"/></a>
  <a href="https://www.npmjs.com/package/reasonix"><img src="https://img.shields.io/npm/dm/reasonix.svg?style=flat-square&color=3fb950&labelColor=161b22&label=downloads" alt="downloads"/></a>
</p>

---

# Reasonix — DeepSeek-Native Coding Agent Framework

Reasonix is a coding agent framework deeply optimized for **DeepSeek V4 series models**. Its cache-first architecture significantly reduces API token costs, while the flash-first model selection strategy balances quality and cost.

## Key Features

- 🧠 **DeepSeek V4 Native** — Purpose-built for DeepSeek V4 models, leveraging their full reasoning capability
- ⚡ **Cache-First** — System prompt prefix caching dramatically reduces token consumption
- 💰 **Flash-First** — Defaults to V4-Flash with intelligent de-escalation/escalation strategy
- 🛠️ **38+ Native Tools** — File operations, code editing, terminal execution, MCP extensions
- 🌐 **Web Dashboard** — Built-in web management interface with remote access support
- 📦 **One-Command Install** — `npm install -g reasonix` to get started

## Installation

```bash
npm install -g reasonix
```

## Quick Start

```bash
# Set your API Key
export DEEPSEEK_API_KEY='your-deepseek-api-key'

# Start a code editing session
reasonix code /path/to/project

# Run a one-shot task
reasonix run "fix type errors in src/app.ts"
```

## Commands

| Command | Usage |
|---------|-------|
| `reasonix code [dir]` | Code editing session |
| `reasonix chat` | General conversation |
| `reasonix run <task>` | One-shot task execution |
| `reasonix commit` | Generate commit message |
| `reasonix doctor` | Health check |
| `reasonix sessions` | Session management |
| `reasonix stats` | Usage statistics |

## Web Dashboard

```bash
reasonix code --dashboard-port 9100 --dashboard-host 0.0.0.0 /root
```

Access `http://IP:9100/?token=your-token` for the web management interface.

## License

This project is released under the [MIT License](LICENSE).

---

> Upstream project: [esengine/reasonix](https://github.com/esengine/reasonix)
