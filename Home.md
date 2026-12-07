# Torvalds AI Agent Toolkit

**Torvalds** is a local-first AI agent that interacts directly with your operating system and a
wide range of engineering toolkits — Git, GitHub, PostgreSQL/MySQL, APT, Excel, MikroTik routers,
Shodan, and more.

> **Philosophy:** *Tool-first.* Always call a real tool for calculations, file operations and SQL.
> Never simulate a result.

Everything runs on your own hardware. The chat model and the embedding model are served by a local
[Ollama](https://ollama.com) instance — no prompt, file or command ever leaves the machine, and
there is no cloud API fallback.

---

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Clone, virtualenv, dependencies, Ollama, models |
| [Deployment](Deployment) | The one-command install: the script, its phases, its `.env` |
| [Windows](Windows) | Installing and running on Windows 11 — what works, and what does not |
| [Configuration](Configuration) | LLM, database, cache, statistics, HITL, context guard |
| [Toolkits](Toolkits) | Every toolkit and what it can do |
| [Usage](Usage) | Runtime commands, chat sessions, router and Shodan commands |
| [TUI](TUI) | The multi-window console — the panes, the hot-keys, and how a binding is changed |
| [Architecture](Architecture) | Orchestrators, components, event flow, project layout |
| [Database](Database) | PostgreSQL setup, the schema, and Sqitch migrations |
| [Contributing](Contributing) | Branching, commit style, the development workflow |

---

## Quick start

```bash
git clone https://github.com/KostiantynBushko/agent-torvalds.git
cd agent-torvalds

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt

# Two local models — see the Installation page
ollama pull richardyoung/qwen3.6-27b-abliterated:Q4_K_M   # chat + tool calling
ollama pull nomic-embed-text                               # embeddings

python agent-torvalds.py
```

Then just ask for something:

```
> What is the current directory?
> List the open pull requests.
> Install the ripgrep package.
> Show me the tables in the PostgreSQL database.
```

---

## What makes it different

| Capability | Detail |
|---|---|
| **Local-first LLM** | Chat and embedding models from a local Ollama server. Nothing leaves the machine. |
| **Real tool execution** | Shell, PowerShell, SQL, Git, GitHub API, package managers, network devices. |
| **Human-in-the-Loop** | The agent can stop and ask you a question. Default timeout is `-1` — it waits for you indefinitely. |
| **Persistent chat memory** | Conversations survive restarts, isolated per session and per user. |
| **On-demand tool loading** | Semantic retrieval keeps the context window small instead of loading every tool. |
| **Optional context guard** | `--context-guard-on` trims the prompt to the model's real window. Off by default. |
| **Per-request statistics** | Token usage, timing, tool calls and errors, rendered with Rich. |
| **Project awareness** | Register projects, get tool recommendations and per-project context injected into the prompt. |
| **Multi-window TUI** | `agent-torvalds-mw.py` — a multi-pane Rich console with parallel workflows, with panes that scroll and panes that hide. See the [TUI](TUI) page. |
| **One-command installation** | `deploy/deploy-torvalds.sh` — the system packages, the virtual environment, Ollama, the database and the `.env`, on a machine that does not have Python yet. See the [Deployment](Deployment) page. |
| **Router control** | MikroTik RouterOS over SSH, with risk-classified writes and approval for destructive changes. |

---

## Safety posture

- Destructive router changes require **explicit human approval** and take an automatic `/export`
  backup first.
- The agent modifies the repository on a **branch of its own**, and a commit or a push needs the
  operator's approval.
- The PostgreSQL credentials live in `db_toolkit_config.yaml`, which is not committed with real
  secrets.

---

## Repository

| Resource | Link |
|---|---|
| Source | [github.com/KostiantynBushko/agent-torvalds](https://github.com/KostiantynBushko/agent-torvalds) |
| Issues | [Issues](https://github.com/KostiantynBushko/agent-torvalds/issues) |
| Changelog | [CHANGELOG.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/CHANGELOG.md) |
| Deployment guide | [DEPLOYMENT.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/DEPLOYMENT.md) |
| The deployment script | [deploy/README.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/deploy/README.md) |
| Local LLM setup | [docs/ollama-setup.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/ollama-setup.md) |
| MikroTik RouterOS Toolkit | [docs/mikrotik-toolkit.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/mikrotik-toolkit.md) |
| Shodan Toolkit | [docs/shodan-toolkit.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/shodan-toolkit.md) |
| The hot-keys of the TUI | [docs/tui/hotkeys.md](https://github.com/KostiantynBushko/agent-torvalds/blob/feature/tui-hotkeys/docs/tui/hotkeys.md) |
| The development rules | [DEVELOPMENT_RULES.md](https://github.com/KostiantynBushko/agent-torvalds/blob/master/DEVELOPMENT_RULES.md) |
| License | MIT |
