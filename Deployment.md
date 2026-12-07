# Deployment

Torvalds can be installed by hand — see the [Installation](Installation) page — or by the
**deployment script**, which does the whole thing in one pass, on a machine that does not even have
Python yet.

| | |
|---|---|
| The script | [`deploy/deploy-torvalds.sh`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/deploy/deploy-torvalds.sh) |
| The folder | [`deploy/README.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/deploy/README.md) — what the folder holds, and its contract |
| The long guide | [`DEPLOYMENT.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/DEPLOYMENT.md) — all seventeen sections, by hand and by script |

---

## The one command

```bash
git clone https://github.com/KostiantynBushko/agent-torvalds.git
cd agent-torvalds
sudo ./deploy/deploy-torvalds.sh
```

That is the whole installation: the system packages, the Python virtual environment, Ollama with
both models, the database schema, and a starter `.env`.

**On a machine without Python.** The script does not need one to start. It installs the interpreter
itself, and the hard check for a usable Python runs *after* the packages are in — an earlier
version of the script died on exactly the machine it existed to fix.

---

## The eight phases

| Phase | What it does |
|---|---|
| 1. Pre-flight | root check, the log file, the sudo timestamp, the interpreter |
| 2. System detection | the distribution, the package manager, the architecture |
| 3. System packages | `build-essential`, `curl`, `git`, `python3`, `python3-venv`, `python3-pip` |
| 4. PostgreSQL | the server, the database, the user, the schema |
| 5. Virtual environment | `.venv`, the pinned dependencies, the self-repair of a half-built environment |
| 6. Ollama | the server, the systemd service, the chat model, the embedding model |
| 7. Configuration | the `.env`, the database configuration |
| 8. Verification | every step is checked, and the result is reported |

---

## The options

```
-n, --non-interactive   Run without prompts (use all defaults)
-s, --skip-ollama       Skip Ollama installation and model download
-p, --skip-pip          Skip Python pip dependency installation
-w, --with-postgres     Install and configure PostgreSQL database
-m, --model MODEL       Ollama chat model
-e, --embedding-model   Ollama embedding model
-l, --log-file PATH     Log file path
-d, --deploy-dir PATH   Deployment directory
-h, --help              Show the help and exit
-v, --version           Show the version and exit
```

`--help` and `--version` are **queries**: they print to stdout and exit 0, and they never start a
deployment. An **unknown option fails** with a non-zero exit — it does not print the help and report
success.

---

## The `.env` it writes

The script writes a starter `.env` with the variables the agent **actually reads**:

| Variable | What it is |
|---|---|
| `TORVALDS_MODEL` | the chat model |
| `TORVALDS_OLLAMA_HOST` | the Ollama endpoint |
| `TORVALDS_EMBEDDING_MODEL` | written for reference — the retriever hard-codes `nomic-embed-text` |

An earlier version wrote `TORVALDS_CHAT_MODEL` and `TORVALDS_OLLAMA_BASE_URL`, and the agent read
neither — so the `.env` it produced configured nothing.

---

## Running it without a terminal

A non-interactive run has to obtain `sudo` by itself. Two details make that work:

1. **sudo keys its cached timestamp on the terminal.** A cache created by the calling shell is not
   visible to a script, so the script establishes its **own** timestamp — from `SUDO_PASSWORD`, or
   from the file named by `SUDO_PASSWORD_FILE`.
2. **`sudo VAR=value cmd` may be refused outright.** sudo only honours a variable set on the
   command line when the `setenv` option is in sudoers, or when the variable survives `env_reset` —
   and neither is guaranteed. When the variable is refused, sudo aborts the whole command. The form
   the script uses is `sudo env DEBIAN_FRONTEND=noninteractive apt-get ...`, which always works,
   because `env` runs *as root*, after sudo has already reset the environment.

---

## The contract

The `deploy/` folder is guarded by **eleven invariants** — over the folder and over the behaviour of
the script — and the harness is guarded by a proof that it catches **eleven deliberate drifts**,
one per invariant.

```bash
python deploy/tests/verify_deploy_layout.py
python deploy/tests/verify_harness_catches_regressions.py
python -m pytest deploy/tests -q
```

A check that has never failed proves nothing, and the drift proof found a hole in the harness: one
of the checks could not see the form of the `sudo` call the script actually uses, so it would have
passed on a script that had broken exactly the thing it was written to protect.

The tests run in the CI, through the same gate as everything else.

---

## The MCP servers

The deployment script does **not** create the file of the MCP servers, and that is deliberate: the
file is optional, and its absence *is* the "off" state. An agent without it has no MCP tools and
runs exactly as it does today.

The file is written by hand, next to the configuration of the agent — `~/.config/torvalds/mcp.toml`
on Linux, `~/Library/Application Support/torvalds/mcp.toml` on macOS,
`%APPDATA%\torvalds\mcp.toml` on Windows. The [Configuration](Configuration) page carries the
fields and an example.

---

## The log

The script logs to `/var/log/torvalds-deploy.log`, which only root may create. The file is made
writable before anything is redirected to it, and it falls back to `~/.torvalds/logs/` — an
unwritable log file is not a harmless warning: a redirection that cannot be opened means the
command does not run at all.

---

## See also

- [Installation](Installation) — the manual installation, step by step
- [Windows](Windows) — the manual installation on Windows 11
- [Configuration](Configuration) — the environment variables the agent reads
- [Architecture](Architecture) — where the script and the folder sit in the project
