# Installation

Torvalds is a Python project with a local LLM backend. Installation has three parts: the code, the
Python environment, and the Ollama models.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.10+ | 3.11+ recommended |
| Git | for cloning and for the Git toolkit |
| Ollama | the local LLM server — **mandatory**, there is no cloud fallback |
| ~20 GB disk | the default chat model alone is ~16 GB |
| 16 GB RAM | for the default 27B chat model at Q4_K_M |

---

## 1. Clone the repository

```bash
git clone https://github.com/KostiantynBushko/agent-torvalds.git
cd agent-torvalds
```

> **Or let the script do the whole thing.** `deploy/deploy-torvalds.sh` performs the system packages,
> the virtual environment, Ollama with the models and a starter `.env` in one pass — on a machine
> that does not have Python either. See the [Deployment](Deployment) page.
>
> **On Windows 11**, the script does not run — it is bash. The steps above are the installation
> there, and the [Windows](Windows) page says what works and what does not.

---

## 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

---

## 3. Install the dependencies

```bash
pip install -r requirements.txt
```

A pinned CI lockfile is also available if you want a reproducible environment:

```bash
pip install -r requirements-ci.lock
```

---

## 4. Install Ollama

Torvalds needs a local Ollama server. It provides **both** the chat model and the embedding model.

**Linux** — installs the binary to `/usr/local/bin/ollama` and registers a `systemd` service that
starts on boot:

```bash
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl start ollama     # usually already running
sudo systemctl status ollama
```

**macOS** — via Homebrew, or download `Ollama-darwin.zip` from
<https://ollama.com/download>:

```bash
brew install ollama
ollama serve                   # the desktop app starts the server for you
```

**Windows** — download `OllamaSetup.exe` from <https://ollama.com/download> and run it. The app
starts the server automatically.

**Docker** — a containerised server with the models in a named volume:

```bash
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

---

## 5. Pull the models

Torvalds needs **two** models:

| Purpose | Model | Required for | Size |
|---|---|---|---|
| Chat & tool calling | `richardyoung/qwen3.6-27b-abliterated:Q4_K_M` (default) | every run | ~16 GB |
| Embeddings | `nomic-embed-text` | the default tool-retrieval mode | ~274 MB |

```bash
ollama pull richardyoung/qwen3.6-27b-abliterated:Q4_K_M
ollama pull nomic-embed-text

ollama list                     # confirm both are present
```

> The embedding model is only needed in the **default (retriever) mode**. With `--full` or
> `--select` the agent loads the tools directly and never builds the vector index, so
> `nomic-embed-text` can be skipped.

### Smaller chat models

If the 16 GB model does not fit your machine:

```bash
ollama pull qwen2.5-coder:7b-instruct-q4_K_M                                # ~4.7 GB
ollama pull richardyoung/qwen3-8b-abliterated:Q4_K_M                         # ~5.0 GB
ollama pull richardyoung/qwen2.5-coder-14b-instruct-abliterated:Q4_K_M      # ~9.0 GB
```

---

## 6. Verify the chain

Before starting the agent, confirm both models answer:

```bash
# Chat model
curl http://localhost:11434/api/generate -d '{
  "model": "richardyoung/qwen3.6-27b-abliterated:Q4_K_M",
  "prompt": "say hello",
  "stream": false
}'

# Embedding model
curl http://localhost:11434/api/embeddings -d '{
  "model": "nomic-embed-text",
  "prompt": "hello"
}'
```

Check the server is up at all:

```bash
curl http://localhost:11434/api/version
# {"version":"0.33.2"}
```

---

## 7. Configure the database (optional)

Only needed if you use the database toolkit or the chat-history manager. Edit
`db_toolkit_config.yaml`:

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

See the [Database](Database) page for the schema and the Sqitch migration workflow.

---

## 8. Run the agent

```bash
python agent-torvalds.py
```

The multi-window console variant:

```bash
python agent-torvalds-mw.py
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `connection refused` on `localhost:11434` | Ollama is not running | `sudo systemctl start ollama` or `ollama serve` |
| `model not found` | The model was never pulled | `ollama pull <model-name>`; check `ollama list` |
| Agent starts but ignores tools | The chat model is too weak for tool calling | Use a larger model, or a coder-tuned variant |
| Out of memory during the pull | Not enough RAM/disk for the 27B model | Use a smaller model from the list above |
| `no such column` / `relation does not exist` | The database schema was never created | See the [Database](Database) page |

More detail is in [`docs/ollama-setup.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/ollama-setup.md),
including Docker, remote endpoints and a full troubleshooting matrix.
