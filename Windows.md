# Windows

Torvalds runs on Windows 11. The **classic console** works today; the **multi-window TUI** does
not, and the reason is one line of code. This page says what works, what does not, and how to
install the agent by hand.

There is **no one-command installer for Windows yet**. The deployment script is bash and it does
not run here — see [Deployment](Deployment) for the Linux story, and the
[proposal](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/proposals/windows-11-installer.md)
for the plan of the Windows one.

---

## What works

| | |
|---|---|
| **The classic console** | `python agent-torvalds.py` — works |
| **The Windows PowerShell toolkit** | six operations, loaded only on Windows |
| **The configuration paths** | `%APPDATA%`, `%LOCALAPPDATA%` — the convention of the platform |
| **The dependencies** | every native dependency ships a Windows wheel |
| **The Human-in-the-Loop** | the console method — the default |

## What does not

| | |
|---|---|
| **The multi-window TUI** | `python agent-torvalds-mw.py` — **crashes when the pane starts** |
| **The `whiptail` HITL method** | `whiptail` is a Linux binary; the console method is the one to use |
| **The one-command installer** | does not exist yet |

---

## Install it by hand

### 1. Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.10+ | 3.11+ recommended |
| Git | for cloning and for the Git toolkit |
| Ollama | the local LLM server — **mandatory**, there is no cloud fallback |
| ~20 GB disk | the default chat model alone is ~16 GB |
| 16 GB RAM | for the default 27B chat model at Q4_K_M |

### 2. Clone the repository

```powershell
git clone https://github.com/KostiantynBushko/agent-torvalds.git
cd agent-torvalds
```

### 3. Create the virtual environment

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 4. Install the dependencies

```powershell
pip install -r requirements.txt
```

Every native dependency of the project — `psycopg2-binary`, `pygit2`, `numpy`, `pandas`, `pydantic`
— ships a Windows wheel, and the rest are pure Python. The install needs no compiler.

### 5. Install Ollama

Download `OllamaSetup.exe` from <https://ollama.com/download> and run it. The tray app starts the
server automatically; the binary lands in `%LOCALAPPDATA%\Programs\Ollama`.

### 6. Pull the models

```powershell
ollama pull richardyoung/qwen3.6-27b-abliterated:Q4_K_M   # chat + tool calling
ollama pull nomic-embed-text                               # embeddings
ollama list                                               # confirm both are present
```

> The embedding model is only needed in the **default (retriever) mode**. With `--full` or
> `--select` the agent loads the tools directly and never builds the vector index, so
> `nomic-embed-text` can be skipped.

### 7. Run the agent

```powershell
python agent-torvalds.py
```

---

## The TUI does not start

`python agent-torvalds-mw.py` fails when the process pane is built:

```
AttributeError: module 'os' has no attribute 'sysconf'
```

`os.sysconf` is **Unix-only**, and the process monitor calls it to learn the page size and the
clock tick. The classic console never loads that module, which is why it works — the failure is in
the construction of the pane, not in the import.

**Use the classic console on Windows.** The TUI is the multi-window variant, and the process pane
is one of its panes.

---

## Where the files live

The agent follows the convention of the platform it runs on, and the file names are the same
everywhere — so the documentation of the project describes one file, and the operator who moves
between the systems finds it where the system expects it.

| What | Where on Windows |
|---|---|
| The configuration | `%APPDATA%\torvalds\config.toml` |
| The state | `%LOCALAPPDATA%\torvalds\state.json` |
| The MCP servers | `%APPDATA%\torvalds\mcp.toml` |
| The logs | `~\.torvalds\logs\` |

`$XDG_CONFIG_HOME` is honoured on **every** platform when it is set — it is an explicit choice of
the operator, and it beats the convention of the system.

The [Configuration](Configuration) page carries the fields of the configuration file and the
variables the agent reads.

---

## The Windows PowerShell toolkit

The Windows counterpart of the Linux toolkit — PowerShell execution, system inspection, and
registry and service queries. It is loaded **only on Windows**, so exactly one of the Windows,
Linux and OS toolkits is ever in the menu.

The toolkit prefers `pwsh` (PowerShell Core 7+) and falls back to `powershell.exe` (Windows
PowerShell 5.1+). Its library half is built on the standard library alone — `subprocess`,
`logging` and `typing` — so it imports no framework and no third-party package.

See the [Toolkits](Toolkits) page for the whole list.

---

## The Human-in-the-Loop

The default input method is **`console`**, and it is pure Python — it works on Windows.

The `whiptail` method does not: `whiptail` is a program of a Linux distribution, and the Windows
machine has no binary of that name. The method reports itself unavailable and the agent falls back
to the console.

```powershell
python agent-torvalds.py --log-level DEBUG
```

The log says which method was chosen.

---

## See also

- [Installation](Installation) — the manual installation, every platform
- [Deployment](Deployment) — the one-command install, on Linux
- [Configuration](Configuration) — the environment variables the agent reads
- [Toolkits](Toolkits) — every toolkit and what it can do
- [TUI](TUI) — the multi-window console
