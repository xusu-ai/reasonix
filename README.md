<p align="center">
  <img src="docs/logo.svg" alt="Reasonix" width="640"/>
</p>

<p align="center">
  <strong>简体中文</strong>
  &nbsp;·&nbsp;
  <a href="./README_EN.md">English</a>
  &nbsp;·&nbsp;
  <a href="https://esengine.github.io/DeepSeek-Reasonix/">官方网站</a>
  &nbsp;·&nbsp;
  <a href="./docs/ARCHITECTURE.md">架构文档</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/reasonix"><img src="https://img.shields.io/npm/v/reasonix.svg?style=flat-square&color=cb3837&labelColor=161b22&logo=npm&logoColor=white" alt="npm version"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/npm/l/reasonix.svg?style=flat-square&color=8b949e&labelColor=161b22" alt="license"/></a>
  <a href="https://www.npmjs.com/package/reasonix"><img src="https://img.shields.io/npm/dm/reasonix.svg?style=flat-square&color=3fb950&labelColor=161b22&label=downloads" alt="downloads"/></a>
</p>

---

# Reasonix — DeepSeek 原生代码代理框架

Reasonix 是一个为 **DeepSeek V4 系列模型** 深度优化的代码代理框架。缓存优先的设计大幅降低 API 调用成本，Flash 优先的模型选择策略在保证质量的同时控制开支。

## 核心特性

- 🧠 **DeepSeek V4 原生** — 专为 DeepSeek V4 模型设计，充分利用其推理能力
- ⚡ **缓存优先** — 系统提示前缀缓存，大幅降低 token 消耗
- 💰 **Flash 优先** — 默认使用 V4-Flash 模型，智能降级/升级策略
- 🛠️ **38+ 原生工具** — 文件操作、代码编辑、终端执行、MCP 扩展
- 🌐 **Web Dashboard** — 内置 Web 管理界面，支持远程访问
- 📦 **一键安装** — `npm install -g reasonix` 即可使用

## 安装

```bash
npm install -g reasonix
```

## 快速开始

```bash
# 设置 API Key
export DEEPSEEK_API_KEY='your-deepseek-api-key'

# 启动代码编辑对话
reasonix code /path/to/project

# 单次任务执行
reasonix run "修复 src/app.ts 中的类型错误"
```

## 命令列表

| 命令 | 用途 |
|------|------|
| `reasonix code [dir]` | 代码编辑对话 |
| `reasonix chat` | 通用对话 |
| `reasonix run <task>` | 单次任务执行 |
| `reasonix commit` | 生成 commit 消息 |
| `reasonix doctor` | 健康检查 |
| `reasonix sessions` | 会话管理 |
| `reasonix stats` | 使用统计 |

## Web Dashboard

```bash
reasonix code --dashboard-port 9100 --dashboard-host 0.0.0.0 /root
```

访问 `http://IP:9100/?token=你的token` 即可使用 Web 管理界面。

## 许可证

本项目基于 [MIT 许可证](LICENSE) 发布。

---

> 上游项目：[esengine/reasonix](https://github.com/esengine/reasonix)
