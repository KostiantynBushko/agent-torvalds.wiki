# Configuration

The pages of this wiki: [Home](Home) · [Installation](Installation) · [Deployment](Deployment) ·
[Configuration](Configuration) · [Toolkits](Toolkits) · [Usage](Usage) · [TUI](TUI) · [Architecture](Architecture) ·
[Database](Database) · [Contributing](Contributing)

Every setting has a default that works out of the box. This page lists the ones you are most
likely to change.

---

## LLM / Ollama

| Setting | How | Default |
|---|---|---|
| Ollama endpoint | `TORVALDS_OLLAMA_HOST` env var, or `components/ollama_config.py` | `http://localhost:11434` |
| Chat model | `ollama pull` + the model name in the agent config | `richardyoung/qwen3.6-27b-abliterated:Q4_K_M` |
| Embedding model | same | `nomic-embed-text` |

```bash
export TORVALDS_OLLAMA_HOST=http://192.168.1.50:11434
```

A remote Ollama server lets several machines share one set of models.

---

## Database

`db_toolkit_config.yaml` holds the connection details for PostgreSQL and MySQL.

```yaml
postgres:
  host: 127.0.0.1
  port: 5432
  user: postgres
  password: postgres

mysql:
  host: 127.0.0.1
  port: 3306
  user: root
  password: root
```

The PostgreSQL database itself is created by `setup_postgres_db.sql` — see the
[Database](Database) page.

---

## Command-line flags

| Flag | Effect |
|---|---|
| `--full` | Load every tool up front instead of using the semantic retriever |
| `--select` | Choose tools interactively at startup |
| `--top-k N` | How many tools the retriever returns per request |
| `--no-tool-recommendations` | Do not inject tool recommendations into the prompt |
| `--no-stats` | Disable the per-request statistics render |
| `--log-level LEVEL` | Set the log verbosity |
| `--no-events` / `--verbose-events` | Suppress or expand the event stream |
| `--no-chat-history` | Do not load or persist chat history |
| `--no-session-select` | Do not prompt for a session at startup |
| `--no-hitl` | Start with Human-in-the-Loop disabled |
| `--hitl-timeout N` | HITL timeout in seconds (`-1` = wait forever) |
| `--hitl-method console\|whiptail` | How the HITL prompt is rendered |
| `--hitl-default-answer TEXT` | Fallback answer used when the HITL timeout expires |
| `--hitl-no-runtime-toggle` | Hide the `\toggle-hitl` runtime command |
| `--project-path PATH` | Load, scan and register a project at startup |
| `--project-type TYPE` | The type of that project |
| `--force-project NAME` | Use a specific registered project |
| `--prompt-template FILE` | Use a custom system-prompt template |
| `--no-prompt-injection` | Do not inject runtime/project context into the prompt |
| `--auto-scan` | Scan and register projects without asking |
| `--no-context-log` | Do not log the size of the prompt with every request to the model |

---

## Human-in-the-Loop

The default timeout is **`-1`**, which means **no timeout**: the agent waits for the answer for as
long as the human needs, and never falls back to the default answer on a timer.

| Value | Meaning |
|---|---|
| `-1` (default) | **No timeout** — wait for the user indefinitely |
| `0` | Expire immediately (useful for scripted runs) |
| `n > 0` | Wait at most *n* seconds, then use the default answer |

```bash
python agent-torvalds.py --hitl-enabled --hitl-method console
python agent-torvalds.py --hitl-enabled --hitl-method console --hitl-timeout 60
python agent-torvalds.py --hitl-disabled
```

The value comes from `--hitl-timeout` or the `TORVALDS_HITL_TIMEOUT` environment variable, and it
applies uniformly to the agent question, the console/whiptail prompt and the multi-window TUI.

---

## The context window

The context guard trims the prompt to the model's real context window, keeping the user request
intact. It is **off by default** and enabled with:

```bash
python agent-torvalds.py --context-guard-on
```

> The model *advertises* a large window (for example 262144 tokens) but the server may run with a
> much smaller one (for example 8192). The debug log records the window the *server* actually uses.
> The agent's own debug log renders the prompt as readable text rather than a Python `repr`, so you
> can see exactly what was sent.

---

## The size of the context

The agent logs the size of the prompt **before every request to the model**:

```
Context: 12 messages, 1,200 tokens, 4.5 KB, 14.6% of the 8,192-token window
```

The prompt is the chat memory (the system prompt, the history of the session, the request of the
user) plus the scratchpad of the run (the assistant turns that asked for a tool, and the tool
results that answered them).  The tokens are counted with the tokenizer the chat memory itself
uses; the bytes are the UTF-8 bytes of the text of the prompt.  The tool schemas travel with every
request too, and they are counted separately.

| Setting | How |
|---|---|
| Off | `--no-context-log`, `logging.context_size = false`, or `TORVALDS_LOG_CONTEXT_SIZE=false` |

The line is written whether the context guard trimmed the prompt or not — the operator has to see
the context grow *before* the guard is needed.

---

## Chat history

| Setting | How |
|---|---|
| Storage | PostgreSQL via the `users` and `chat_sessions` tables |
| Per-user scoping | Configured in the project workspace metadata |
| Disable | `--no-chat-history` |

---

## MikroTik RouterOS

`mikrotik_targets.yaml.example` is the template for real targets — copy it to
`mikrotik_targets.yaml` and fill in your routers. The example file is committed; the real one is
not.

```yaml
targets:
  - name: core-router
    host: 192.168.88.1
    username: admin
    port: 22
    safe_mode: false
```

Host-key verification is enforced: TOFU (trust on first use) on first contact, and a mismatch is
always an error.

---

## Shodan

| Setting | How |
|---|---|
| API key | `SHODAN_API_KEY` environment variable |
| Base URL | `https://api.shodan.io` (override for self-hosted) |

---

## MCP

The MCP servers live in a file of their own, next to the configuration of the agent:

| Platform | Path |
|---|---|
| Linux and the BSDs | `~/.config/torvalds/mcp.toml` |
| macOS | `~/Library/Application Support/torvalds/mcp.toml` |
| Windows | `%APPDATA%\torvalds\mcp.toml` |

The file is **optional** — without it the agent has no MCP tools and runs as it does today. The
absence of the file *is* the "off" state.

```toml
[[servers]]
name = "example"
transport = "http"                 # http | stdio | sse
url = "http://127.0.0.1:8000/mcp"
timeout = 120
enabled = true
description = "An example server: the tasks it keeps, the projects they belong to."
```

| Setting | How |
|---|---|
| The file of the servers | `~/.config/torvalds/mcp.toml`, or `TORVALDS_MCP_CONFIG` for another one |
| The transports | `http`, `stdio` or `sse` |
| The `description` of a server | One sentence — it is what lets the retriever find the tools of the server |

A server that is not running is a **warning**, not a failed boot: the agent starts, the tools of the
other servers are there, and the log says which server did not answer and why.

The servers are **not** a category of the startup tool selection menu. The file of the servers is the
choice of the operator, and the menu asks a different question — which toolkits to load. The tools of
the servers are therefore always with the agent, and the menu shows the categories of the other
toolkits only.

See the [MCP Toolkit README](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/mcp-toolkit/README.md)
for the module reference.

---

## Cache and statistics

| Setting | How |
|---|---|
| Cache location | Configured in the cache module; persists operational context across sessions |
| Statistics | Enabled by default; disable with `--no-stats` |

---

## Environment variables

| Variable | Purpose |
|---|---|
| `TORVALDS_OLLAMA_HOST` | Ollama endpoint |
| `TORVALDS_HITL_TIMEOUT` | HITL timeout in seconds |
| `SHODAN_API_KEY` | Shodan API key |
| `GITHUB_TOKEN` | GitHub API token for the GitHub toolkit |
| `TORVALDS_MCP_CONFIG` | The file of the MCP servers |

The **complete** reference is in the
[README's configuration section](https://github.com/KostiantynBushko/agent-torvalds#configuration).
This page carries the short list; the README carries every variable, with its default and its
description.

---

## The `.env` file

The agent reads its configuration from the environment, and the deployment script writes a starter
`.env` with the variables the agent **actually reads**:

| Variable | What it is |
|---|---|
| `TORVALDS_MODEL` | the chat model |
| `TORVALDS_OLLAMA_HOST` | the Ollama endpoint |
| `TORVALDS_EMBEDDING_MODEL` | written for reference only — the retriever hard-codes `nomic-embed-text` |

An earlier version of the script wrote `TORVALDS_CHAT_MODEL` and `TORVALDS_OLLAMA_BASE_URL`, and the
agent read neither — so the `.env` it produced configured nothing. The names above are the ones in
`components/ollama_config.py` and in the orchestrators.

See the [Deployment](Deployment) page for the script that writes it.
