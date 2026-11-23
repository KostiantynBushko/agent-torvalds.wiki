# Usage

The pages of this wiki: [Home](Home) · [Installation](Installation) · [Deployment](Deployment) ·
[Configuration](Configuration) · [Toolkits](Toolkits) · [TUI](TUI) · [Architecture](Architecture) ·
[Database](Database) · [Contributing](Contributing)

The source of all of it is
[github.com/KostiantynBushko/agent-torvalds](https://github.com/KostiantynBushko/agent-torvalds).

---

## Runtime commands

Commands are typed at the prompt and start with a backslash. `\help` lists everything available in
the current session — the list is filtered by the features that are actually enabled, so it never
advertises a command that would not work.

| Command | Description |
|---|---|
| `\help` | Show this help message with every available command. |
| `\clear` | Clear the current document viewer pane. |
| `\exit` | Exit the Torvalds agent session. |
| `\stats` | View the request statistics summary (tokens, calls, errors). |
| `\tools` | Open the interactive tool category selection menu. |
| `\tool-list` | List every available tool with its description. |
| `\tool-select` | Select tool categories non-interactively (e.g. `1-3,7`). |
| `\toggle-hitl` | Toggle Human-in-the-Loop confirmations on or off. |
| `\hitl-on` | Enable Human-in-the-Loop confirmations. |
| `\hitl-off` | Disable Human-in-the-Loop confirmations. |
| `\hitl-status` | Show HITL configuration, question counts and timeouts. |
| `\hitl-help` | Show the Human-in-the-Loop command cheat sheet. |
| `\projects` | List the projects registered in the workspace. |
| `\project-info` | Show details for a registered project. |
| `\project-status` | Show the git status of the active project. |
| `\project-summary` | Show a full workspace summary. |
| `\routers` | List the configured MikroTik routers and their status. |
| `\router-health` | Show the health of a MikroTik router (CPU, memory, disk). |
| `\router-interfaces` | List the network interfaces of a MikroTik router. |
| `\router-backup` | Export the configuration of a MikroTik router. |
| `\chat-sessions` | List all chat sessions for the current user. |
| `\chat-select` | Switch the active chat session. |
| `\chat-create` | Create a new chat session. |
| `\chat-delete` | Delete a chat session. |
| `\chat-rename` | Rename a chat session. |
| `\chat-info` | Show details of the active chat session. |
| `\chat-clear` | Clear the active session message history. |
| `\chat-user` | Show or change your own settings. |

> `\chat-create` and `\chat-rename` split on whitespace, so use a **single-word** name there. The
> startup menu's `new <name>` form keeps the full name.

---

## Chat sessions

```python
from chat_manager import ChatHistoryManager, SessionType

manager = ChatHistoryManager()
```

Sessions are isolated: messages stay inside the session that produced them, and everything is
scoped per user and persisted in PostgreSQL.

```
\chat-sessions              # list all sessions
\chat-select <session_id>   # switch the active session
\chat-create <name> [type]  # create a session (single-word name)
\chat-delete <session_id>   # delete a session
\chat-rename <id> <name>    # rename a session
\chat-info                  # show the active session
\chat-clear                 # clear the active session's message history
\chat-user                  # show your own settings
\chat-user get <key>        # show one setting
\chat-user set <key> <val>  # change one setting
\chat-user help             # list the settings and their ranges
```

---

## Example conversations

### Math operations

```
> What is 17 * 23 squared?
```

### System operations

```
> What is the current directory, and what files are in it?
```

### Linux shell

```
> Run `df -h` and tell me which filesystem is the fullest.
```

### Windows PowerShell

```
> Get the free disk space on every drive.
```

### Git

```
> Show me the last five commits on this branch.
```

### GitHub pull requests

```
> Create a PR for the current branch, and list the open ones.
```

### APT packages

```
> Install ripgrep, and resolve and install any missing command.
```

### Database

```
> Show me the tables in the PostgreSQL database, then count the rows in the users table.
```

### Excel

```
> Read the "Orders" sheet of report.xlsx as a list of dicts, then write the top ten rows to
  top10.xlsx.
```

### Cache

```python
cached_dir = load_from_cache("context.current_directory")
status = get_cache_status()
```

### Router operations

```
> Show the health of the core-router target, and back up its configuration first.
```

### Deployment

The agent can install itself. See the [Deployment](Deployment) page for the one command, the eight
phases and the `.env` it writes.

---

## Human-in-the-Loop

When the agent needs a decision it stops and asks. The default timeout is `-1` — **no timeout** —
so the agent waits for you as long as you need.

```
\hitl-status   # show the current HITL status
\toggle-hitl   # toggle HITL on/off
\hitl-on       # enable HITL
\hitl-off      # disable HITL
```

The prompt is rendered by the console input module or by `whiptail`, chosen with `--hitl-method`.

---

## Statistics

Statistics are collected automatically and rendered after each request.

```bash
python agent-torvalds.py --no-stats      # disable the per-request render
```

Use `\stats` to view the historical summary — token usage, timing, tool invocations and error
tracking.

The size of the prompt is logged with every request to the model, so the context is seen to grow
before it overflows:

```
Context: 12 messages, 1,200 tokens, 4.5 KB, 14.6% of the 8,192-token window
```

```bash
python agent-torvalds.py --no-context-log    # do not write that line
```

---

## Tool loading

By default the agent uses a **semantic retriever**: only the tools relevant to your question are
injected into the prompt, which keeps the context window small. To change that:

```bash
python agent-torvalds.py --full              # load every tool up front
python agent-torvalds.py --select            # pick tools interactively
python agent-torvalds.py --top-k 20          # widen the retriever's result set
```

At runtime, `\tool-list` shows what is available, `\tool-select` picks categories without the
menu, and `\tools` opens the interactive selection menu.
