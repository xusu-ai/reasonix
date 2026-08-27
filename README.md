

<p align="center">
  <img src="docs/logo.svg" alt="Reasonix" width="640"/>
</p>

<p align="center">
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="Runtime" src="https://img.shields.io/badge/runtime-Node.js%2022%2B-brightgreen?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" />
  <img alt="WebUI" src="https://img.shields.io/badge/WebUI-Single%20Page-brightgreen?style=flat-square" />
  <img alt="npm" src="https://img.shields.io/npm/v/reasonix.svg?style=flat-square" />
</p>

<br/>

<h3 align="center">AI Coding in a Single Web Page — Pure Node.js, Zero GPU, Any Browser</h3>

<p align="center">
  Deploy on your server. Code from any device with a browser. No IDE, no plugins, no SSH needed.
</p>

<br/>

---

## 🎯 Overview

**Reasonix** is a full-featured AI coding assistant with a **single-page WebUI** — one HTML page handles chat, code generation, file management, model configuration, and more.

Designed for **remote server deployment** and **browser-based programming**:
- 🖥️ Deploy once on your server, access from phone, tablet, or any computer
- 🟢 **Pure Node.js** — no Bun, no Docker, no CUDA, no GPU required
- 💻 **Runs on vintage hardware** — no AVX/AVX2 needed, works on 1-core 1GB RAM VPS
- 🌐 **Zero client install** — all you need is a browser

---

## 🌐 Single-Page WebUI

Everything in one page. Open your browser and start coding:

| Feature | Description |
|---------|-------------|
| 💬 **AI Chat + Code** | Chat on the left, generated code on the right |
| 📝 **Built-in Editor** | Edit server files directly in the browser |
| 🔄 **Streaming Output** | Real-time AI reasoning and code generation |
| 📂 **File Tree** | Browse, create, and manage server-side projects |
| ⚙️ **One-Click Config** | Manage models, API keys, and providers online |
| 📊 **Cache Monitor** | DeepSeek prompt cache hit rate at a glance |
| 🔌 **MCP Support** | Connect MCP servers for extended tool use |

---

## 🚀 Quick Start

### Requirements

- **Node.js** 22.0.0 or higher
- **npm** 10+
- **DeepSeek API key** — set `DEEPSEEK_API_KEY` or configure it in the WebUI after the server starts

### Install & Run

```bash
git clone https://github.com/xusu-ai/reasonix.git
cd reasonix
npm install
npm run build

# Start the web server on port 9100
node dist/cli/index.js serve --port 9100 --hostname 0.0.0.0

# Open http://your-server-ip:9100 in your browser — start coding!
```

> 💡 No GPU. No Docker. No AVX. Just Node.js and a browser.

---

## 🏗️ Why Reasonix

| Aspect | Traditional Setup | Reasonix |
|--------|-----------------|----------|
| 🔧 Installation | IDE + language runtimes + plugins + Docker | **Just Node.js** |
| 🌍 Remote Work | SSH / VSCode Remote / VPN | **Any browser, anywhere** |
| 💻 Client Setup | Install on every machine | **Zero client install** |
| ⚡ Hardware | Needs modern CPU (AVX/AVX2) or GPU | **Runs on 1C1G VPS, vintage CPUs** |
| 🐳 Dependencies | Docker, CUDA, Python, etc. | **Pure Node.js, nothing else** |

---

## ⚡ Advanced Features

- **DeepSeek-Native Architecture** — optimized for DeepSeek prefix-cache stability, keeping token costs low across long sessions
- **Streaming Reasoning** — see AI thinking in real time
- **File Management** — browse, edit, upload, download server files
- **Project Tree** — navigate server-side codebase from the browser
- **Multi-Provider Support** — connect to OpenAI, Anthropic, and other LLM providers
- **MCP Integration** — extend capabilities with MCP-compatible tools
- **Dashboard** — monitor usage, cache hits, session history

---

## 📦 Install via npm (CLI)

```bash
npm install -g reasonix
reasonix code my-project
```

Or run without installing:

```bash
npx reasonix code
```

---

## 🪪 License

MIT
