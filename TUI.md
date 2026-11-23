# TUI

The pages of this wiki: [Home](Home) · [Installation](Installation) · [Deployment](Deployment) ·
[Configuration](Configuration) · [Toolkits](Toolkits) · [Usage](Usage) · [TUI](TUI) ·
[Architecture](Architecture) ·
[Database](Database) · [Contributing](Contributing)

`agent-torvalds-mw.py` is the **multi-window console** — a persistent terminal interface with a
document pane, a progress pane, a telemetry pane and a command bar. Every command of the classic
console works in it, and it has commands of its own.

---

## The interface

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⚡ TORVALDS AGENT   Model: …   Mem: … msgs   HITL: ON   Uptime: …    │  header
├──────────────────────────────────────┬───────────────────────────────┤
│                                      │ ⚡ Workflow & Tool Progress    │
│                                      │                               │
│         Markdown Document Viewer     │   Workflow Iteration: [███] 3/8│
│                                      │                               │
│         (the answer of the agent,    │   Recent Tool Tasks:          │
│          the documents, the logs)    │    ⠹ execute_shell_command     │
│                                      │      └ python scripts/ci.py   │
│                                      │    ✔ execute_shell_command     │
│                                      │      └ pytest tests/ -x       │
├──────────────────────────────────────┤                               │
│                                      │ ⚡ Agent Telemetry & State     │
│                                      │                               │
│                                      │   Mode      On-Demand         │
│                                      │   Cache     12/40 (30%)       │
│                                      │   Prompt    8,240 tok         │
├──────────────────────────────────────┴───────────────────────────────┤
│ >>> [Enter to send]              [\stats | \tools | \keys | \exit]  │  command bar
└──────────────────────────────────────────────────────────────────────┘
```

| Pane | Where | What it holds |
|---|---|---|
| **document** | the left | the answer of the agent, the documents, the output of the commands |
| **progress** | the sidebar, above | the workflow iteration and the tools the agent runs |
| **telemetry** | the sidebar, below | the counters, the size of the prompt, the tools the agent has |
| **command bar** | the bottom | where the operator types |

The **document pane is the selected one from the first frame** — the mark `▶` and the brighter
border are on the screen from the start, and nothing has to be pressed to get there.

The **recent tool tasks are a stack**: the newest completion is on the top of it, the task that ran
before it is right below it, and it **grows down**. The task that runs now is **pinned on top of
the pane**, so the operator always sees the command that runs.

---

## The keys at a glance

The hot-keys move the focus between the panes, scroll what is inside them, and take the two panes
of the sidebar out of the way when they are not needed.

| Key | What it does | Where it is live |
|---|---|---|
| **`Ctrl+T`** | Show or hide the *Agent Telemetry & State* pane | always |
| **`Ctrl+P`** | Show or hide the *Workflow & Tool Progress* pane | always |
| **`Tab`** | Move the focus to the next pane | always |
| **`Shift+Tab`** | Move the focus to the previous pane | always |
| **`Esc`** | Give the focus back to the command bar | always |
| **`Up`** / **`Down`** | Scroll the focused pane by one line | a pane has the focus |
| **`PgUp`** / **`PgDn`** | Scroll the focused pane by one page | a pane has the focus |
| **`Home`** / **`End`** | Go to the top / the bottom of the focused pane | a pane has the focus |

The keys of the command bar are the ones the TUI has always had — `Enter` sends, `Left` / `Right`
move the cursor, `Home` / `End` jump to the ends of the line, `Ctrl+C` / `Ctrl+D` clear the bar or
leave the TUI when it is empty.

**The rule that makes it safe**: a printable character always goes into the command bar, and it
takes the focus back with it. The operator is never trapped in a pane — he scrolls the progress
pane, he types a character, and he is at the command bar again, with the character in the buffer.

**The chords are always live.** `Ctrl+T`, `Ctrl+P`, `Tab`, `Shift+Tab` and `Esc` work while the
operator is typing, because a chord carries no text and cannot eat what is being written.

**`\keys` shows the whole list**, with the bindings the operator has today. It is a command of its
own — it is *not* part of `\help`, which lists the commands.

---

## Changing a binding

The bindings live in the configuration file the agent already has, in a `[hotkeys]` section:

| Platform | The file |
|---|---|
| Linux and the BSDs | `~/.config/torvalds/config.toml` |
| macOS | `~/Library/Application Support/torvalds/config.toml` |
| Windows | `%APPDATA%\torvalds\config.toml` |

`$XDG_CONFIG_HOME` is honoured on **every** platform, and `$TORVALDS_CONFIG` points at another
file.

```toml
[hotkeys]
# Show or hide the *Agent Telemetry & State* pane.
# toggle_telemetry = "Ctrl+T"
# Give the focus to the next pane.
# focus_next = "Tab"
# Scroll the focused pane by one line.
# scroll_up = "Up"
```

Every line is a comment, so the file changes nothing until a line is uncommented.

| The file says | The effect |
|---|---|
| nothing about the action | the **default** stands |
| `toggle_telemetry = "Ctrl+Y"` | the action is bound to `Ctrl+Y` — **and `Ctrl+T` is free again** |
| `focus_previous = ""` | the action is **unbound** — the key is free, the action does nothing |
| `toggle_telemetry = "Ctrl+Alt+Y"` | **refused** — `Alt` belongs to the desktop: a warning, and the default stands |

The replacement is per action, and it frees the old key. There is no list of bindings to keep in
sync: the operator moves one action, and the key it had is free.

**A refusal is a warning, never a crash.** The TUI starts, the default stands, and the operator is
told which setting of which file was refused and why.

The file is read when the agent starts, so a binding takes effect on the **next start**.

---

## The commands of the console

Every command of the classic console works in the TUI. These are the ones of its own:

| Command | What it does |
|---|---|
| `\keys` | Every key of the TUI — the keys of the command bar and the hot-keys of the panes |
| `\config` | The effective configuration, and where every value came from |
| `\clear` | Clear the document pane |
| `\exit` | Leave the agent |

---

## The documents of the console

The console has its own folder of documentation in the repository, and the hot-keys are documented
there in full — the operator's guide, and then the design and the implementation behind it.

| | |
|---|---|
| The hot-keys of the TUI | [`docs/tui/hotkeys.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/feature/tui-hotkeys/docs/tui/hotkeys.md) — the panes that scroll, the panes that hide, and how the operator changes a binding |
| The documentation of the console | [`docs/tui/README.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/feature/tui-hotkeys/docs/tui/README.md) — the index of the documents of the TUI |

The full guide is the authority on the bindings. This page is the summary — the `\keys` screen is
the authority on the bindings the operator has **today**, because it is rendered from the same
table the TUI uses.
