<p align="center">
  <img src="assets/banner.png" alt="ContextMesh" width="100%">
</p>

# ContextMesh ☤

<p align="center">
  <a href="https://github.com/Vipa22aiml/contextmesh"><img src="https://img.shields.io/badge/GitHub-ContextMesh-181717?style=for-the-badge&logo=github" alt="GitHub"></a>
  <a href="https://github.com/Vipa22aiml/contextmesh/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT"></a>
  <a href="#"><img src="https://img.shields.io/badge/Project-CMRIT-blue?style=for-the-badge" alt="CMRIT"></a>
</p>

**ContextMesh** — An AI agent platform focused on cross-application connectivity through the Model Context Protocol (MCP). Built as a final-year academic project at **CMR Institute of Technology (CMRIT), Department of AIML**, ContextMesh enables intelligent agents to bridge across applications, tools, and services in a unified, extensible ecosystem.

ContextMesh features a built-in learning loop — it creates skills from experience, improves them during use, persists knowledge across sessions, searches its own past conversations, and builds a deepening model of who you are over time. Run it on a $5 VPS, a GPU cluster, or serverless infrastructure that costs nearly nothing when idle. It's not tied to your laptop — talk to it from Telegram while it works on a cloud VM.

Use any model you want — OpenRouter (200+ models), NovitaAI, NVIDIA NIM, Hugging Face, OpenAI, Anthropic, or your own endpoint. Switch with `contextmesh model` — no code changes, no lock-in.

<table>
<tr><td><b>A real terminal interface</b></td><td>Full TUI with multiline editing, slash-command autocomplete, conversation history, interrupt-and-redirect, and streaming tool output.</td></tr>
<tr><td><b>Lives where you do</b></td><td>Telegram, Discord, Slack, WhatsApp, Signal, and CLI — all from a single gateway process. Voice memo transcription, cross-platform conversation continuity.</td></tr>
<tr><td><b>A closed learning loop</b></td><td>Agent-curated memory with periodic nudges. Autonomous skill creation after complex tasks. Skills self-improve during use. FTS5 session search with LLM summarization for cross-session recall.</td></tr>
<tr><td><b>MCP-first architecture</b></td><td>Native MCP client that auto-discovers tools from any MCP server. Connect Claude Code, VS Code extensions, browser tools, and custom agents through a unified protocol.</td></tr>
<tr><td><b>Scheduled automations</b></td><td>Built-in cron scheduler with delivery to any platform. Daily reports, nightly backups, weekly audits — all in natural language, running unattended.</td></tr>
<tr><td><b>Delegates and parallelizes</b></td><td>Spawn isolated subagents for parallel workstreams. Write Python scripts that call tools via RPC, collapsing multi-step pipelines into zero-context-cost turns.</td></tr>
<tr><td><b>Runs anywhere, not just your laptop</b></td><td>Seven terminal backends — local, Docker, SSH, Singularity, Modal, Daytona, and Vercel Sandbox. Run it on a $5 VPS or a GPU cluster.</td></tr>
<tr><td><b>Research-ready</b></td><td>Batch trajectory generation, trajectory compression for training the next generation of tool-calling models.</td></tr>
<tr><td><b>Multi-agent orchestration</b></td><td>Kanban-based task decomposition with parallel worker agents. Orchestrate complex workflows across specialized sub-agents.</td></tr>
</table>

---

## Project Overview

ContextMesh is a fork of the Hermes Agent project, adapted and extended as part of a final-year academic research project at CMRIT's Department of AIML. The core focus is enhancing **cross-application AI agent connectivity** using the Model Context Protocol (MCP).

**Team:**
- Viraat M Paldar
- Likitha
- Keerthi Reddy
- Thimmana Gouda

**Guide:** Shijili P T  
**Institution:** CMR Institute of Technology, Department of AIML

---

## Quick Install

### Linux, macOS, WSL2, Termux

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

> **Note:** The upstream install script works for setting up dependencies. After installation, clone this repository for the ContextMesh-branded version.

### Windows (native, PowerShell) — Early Beta

> **Heads up:** Native Windows support is **early beta**. It installs and runs, but hasn't been road-tested as broadly as our Linux/macOS/WSL2 paths.

Run this in PowerShell:

```powershell
iex (irm https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1)
```

After installation:

```bash
source ~/.bashrc    # reload shell (or: source ~/.zshrc)
contextmesh              # start chatting!
```

---

## Getting Started

```bash
contextmesh              # Interactive CLI — start a conversation
contextmesh model        # Choose your LLM provider and model
contextmesh tools        # Configure which tools are enabled
contextmesh config set   # Set individual config values
contextmesh gateway      # Start the messaging gateway (Telegram, Discord, etc.)
contextmesh setup        # Run the full setup wizard (configures everything at once)
contextmesh update       # Update to the latest version
contextmesh doctor       # Diagnose any issues
```

---

## CLI vs Messaging Quick Reference

ContextMesh has two entry points: start the terminal UI with `contextmesh`, or run the gateway and talk to it from Telegram, Discord, Slack, WhatsApp, Signal, or Email.

| Action | CLI | Messaging platforms |
|---------|-----|---------------------|
| Start chatting | `contextmesh` | Run `contextmesh gateway setup` + `contextmesh gateway start`, then send the bot a message |
| Start fresh conversation | `/new` or `/reset` | `/new` or `/reset` |
| Change model | `/model [provider:model]` | `/model [provider:model]` |
| Set a personality | `/personality [name]` | `/personality [name]` |
| Retry or undo the last turn | `/retry`, `/undo` | `/retry`, `/undo` |
| Compress context / check usage | `/compress`, `/usage`, `/insights [--days N]` | `/compress`, `/usage`, `/insights [days]` |
| Browse skills | `/skills` or `/<skill-name>` | `/<skill-name>` |
| Interrupt current work | `Ctrl+C` or send a new message | `/stop` or send a new message |
| Platform-specific status | `/platforms` | `/status`, `/sethome` |

---

## Features

### MCP Integration (Core Focus)

ContextMesh's native MCP client connects to any MCP server — whether stdio-based or HTTP — and auto-discovers all available tools. This enables:

- **Cross-application connectivity** — bridge different applications through a unified protocol
- **Plugin-free extension** — connect new tools without writing any adapter code
- **Multi-agent coordination** — agents can share tools and data through MCP servers
- **Custom tool chains** — chain MCP tools together for complex workflows

Configure MCP servers in `~/.contextmesh/config.yaml`:

```yaml
mcp_servers:
  my-server:
    command: python
    args: ["-m", "mcp_server"]
    transport: stdio
```

### Terminal Backends

| Backend | Description |
|---------|-------------|
| **local** | Run commands directly on your machine |
| **Docker** | Isolated container execution |
| **SSH** | Execute on remote servers |
| **Singularity** | HPC container environment |
| **Modal** | Serverless cloud execution |
| **Daytona** | Dev environment management |
| **Vercel Sandbox** | Edge compute sandbox |

### Skills System

ContextMesh learns from experience. After completing complex tasks, it can autonomously create skills that encode the workflow. Skills are:

- **Self-improving** — ContextMesh refines skills during use based on what works
- **Shareable** — export and import skills via the Skills Hub
- **Searchable** — full-text search across all skills
- **Versioned** — track changes and roll back if needed

### Memory & Learning

- **Persistent memory** — remembers user preferences, environment facts, and conventions across sessions
- **User profiles** — builds a deepening model of who you are
- **Session search** — FTS5-backed retrieval of past conversations
- **Autonomous curation** — periodic nudges to save important information
- **Skill creation** — automatically creates reusable workflows from complex tasks

### Messaging Gateway

Connect ContextMesh to your messaging platforms of choice:

- **Telegram** — full bot support with inline commands
- **Discord** — slash commands and thread support
- **Slack** — workspace integration
- **WhatsApp** — business API connectivity
- **Signal** — private messaging
- **Email** — send and receive via IMAP/SMTP
- **Matrix** — decentralized communication
- **And more** — Mattermost, IRC, Zulip, Google Chat, Microsoft Teams, QQ, WeChat, Feishu, DingTalk

---

## Development Setup

Clone the repository and set up your development environment:

```bash
git clone https://github.com/Vipa22aiml/contextmesh.git
cd contextmesh
./setup-contextmesh.sh     # installs uv, creates venv, installs .[all], symlinks contextmesh
./contextmesh              # auto-detects the venv, no need to `source` first
```

Manual path:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv .venv --python 3.11
source .venv/bin/activate
uv pip install -e ".[all,dev]"
scripts/run_tests.sh
```

---

## Project Structure

```
contextmesh/
├── run_agent.py          # AIAgent class — core conversation loop
├── model_tools.py        # Tool orchestration and discovery
├── toolsets.py           # Toolset definitions
├── cli.py                # CLI orchestrator
├── hermes_state.py       # SessionDB — SQLite session store
├── agent/                # Agent internals (providers, memory, caching)
├── hermes_cli/           # CLI subcommands, setup wizard, plugins loader
├── tools/                # Tool implementations (auto-discovered)
│   └── environments/     # Terminal backends
├── gateway/              # Messaging gateway
│   └── platforms/        # Platform adapters
├── plugins/              # Plugin system (memory, models, tools)
├── skills/               # Built-in skills
├── optional-skills/      # Optional/niche skills
├── cron/                 # Scheduler
├── scripts/              # Utility scripts
├── website/              # Documentation site
└── tests/                # Pytest suite
```

---

## Contributing

We welcome contributions! Since this is an academic project, please reach out to the team before making significant changes.

Quick start for contributors:

```bash
git clone https://github.com/Vipa22aiml/contextmesh.git
cd contextmesh
./setup-contextmesh.sh
./contextmesh
```

---

## Community & Support

- 📚 [Documentation](https://github.com/Vipa22aiml/contextmesh/wiki)
- 🐛 [Issues](https://github.com/Vipa22aiml/contextmesh/issues)
- 📬 Contact: vipa22aiml@cmrit.ac.in

---

## License

MIT — see [LICENSE](LICENSE).

**ContextMesh** — A final-year project by the Department of AIML, CMR Institute of Technology.
