# Architecture

Torvalds is a **LlamaIndex `FunctionAgent`** wrapped in a console application. This page explains how
the pieces fit together.

The pages of this wiki: [Home](Home) · [Installation](Installation) · [Deployment](Deployment) ·
[Configuration](Configuration) · [Toolkits](Toolkits) · [Usage](Usage) · [TUI](TUI) · [Architecture](Architecture) ·
[Database](Database) · [Contributing](Contributing)

---

## The two orchestrators

| Entry point | What it is |
|---|---|
| `agent-torvalds.py` | The classic single-window REPL orchestrator. |
| `agent-torvalds-mw.py` | The multi-window TUI — a multi-pane Rich console with parallel workflows. |
| `agent-torvalds-cpp.py` | The C++ toolkit integration variant. |

Both Python orchestrators build the same system prompt and share the same toolkits, components and
command registry. The multi-window agent was aligned with the classic orchestrator so the two stay
behaviourally identical.

---

## The event loop

The agent runs on **LlamaIndex workflows** — event-driven rather than a simple `agent.run()` call:

1. The orchestrator streams user input into the workflow.
2. The `FunctionAgent` calls a tool.
3. Tool events are published to the event stream.
4. `components/event_consumer.py` receives them and renders output, prompts for Human-in-the-Loop
   answers, and updates the spinner.
5. The agent's final response returns to the REPL.

### Human-in-the-Loop

HITL is implemented as a round-trip through the workflow mechanism:

- `components/hitl_agent.py` overrides `parse_agent_output` and, when the output looks like a
  question, **waits for the human** with `ctx.wait_for_event(AgentQuestionEvent, ...)`.
- `components/hitl_events.py` defines `AgentQuestionEvent` (a subclass of `InputRequiredEvent`) and
  `AgentAnswerEvent` (a subclass of `HumanResponseEvent`).
- `components/event_consumer.py` prompts the user and publishes the answer back, which resumes the
  waiting step.

The two earlier defects this replaced — the question being asked *and* the answer being read from
two different paths — are gone: there is now exactly one prompt path.

---

## The system prompt

The prompt is assembled at runtime rather than being a constant string:

- `project_manager/prompt_engine.py` holds the template and injects the registered project list, the
  active project context, tool recommendations and any per-project custom instructions.
- `components/ollama_config.py` resolves the Ollama endpoint (`TORVALDS_OLLAMA_HOST`).

The prompt carries the agent's operating principles and the development rules, so the
behaviour is identical in every run.

---

## Context management

| Mechanism | Purpose |
|---|---|
| `agent_tool_retriever.py` | Semantic tool retrieval — only relevant tools enter the prompt. |
| `agent_cache_system.py` | Persistent cache of operational context across sessions. |
| Context guard | Optional (`--context-guard-on`) trimming of the prompt to the model's real window, keeping the newest turns so the agent cannot loop. |
| Context metrics | The size of the prompt — messages, tokens, bytes — is logged before every request to the model, so the context is seen to grow before it overflows. |

---

## Project layout

```
agent-torvalds/
├── agent-torvalds.py            # Main orchestrator (the classic REPL agent)
├── agent-torvalds-mw.py         # Multi-window console agent (Rich TUI)
├── agent-torvalds-cpp.py        # C++ toolkit integration
├── agent_cache_system.py        # Persistent cache for operational context
├── agent_tool_retriever.py      # On-demand semantic tool loading
├── agent_tool_selection.py      # Interactive tool category selection
├── db_toolkit_config.yaml       # Database configuration
├── setup_postgres_db.sql        # Database bootstrap
├── requirements.txt             # Dependencies
├── requirements-ci.lock         # Pinned CI dependency set
│
├── toolkits/                    # The capability layer (12 toolkits)
│   ├── os-toolkit/              #   File system and system info
│   ├── linux-toolkit/           #   Shell execution
│   ├── windows-toolkit/         #   PowerShell execution
│   ├── git-toolkit/             #   Local Git workflow
│   ├── github-toolkit/          #   GitHub API and PRs
│   ├── apt-toolkit/             #   Package management
│   ├── db-toolkit/              #   PostgreSQL and MySQL
│   ├── xlsx-toolkit/            #   Excel
│   ├── data-analysis-toolkit/   #   Pandas analysis
│   ├── math-toolkit/            #   Numerics
│   ├── MikroTik-RouterOS/       #   Router control over SSH
│   └── shodan-toolkit/          #   Internet exposure
│
├── components/                  # Internal helpers (not agent tools)
│   ├── command_registry.py      #   The single source of truth for \ commands
│   ├── event_consumer.py        #   Event stream consumer
│   ├── hitl_agent.py            #   HITL workflow step
│   ├── hitl_events.py           #   HITL event definitions
│   ├── human_loop_handler.py    #   HITL handler
│   ├── hitl_timeout.py          #   Timeout semantics
│   ├── console_input_module.py  #   Console prompt
│   ├── whiptail_input_module.py #   Whiptail prompt
│   ├── state_handler.py         #   State management
│   ├── stats_handler.py         #   Statistics
│   ├── spinner_controller.py    #   Spinner control
│   ├── signal_handler.py        #   Signal handling
│   ├── timeout_manager.py       #   Timeouts
│   ├── ollama_config.py         #   Ollama endpoint resolution
│   ├── mikrotik_commands.py     #   MikroTik command surface
│   └── tui/                     #   Multi-window TUI panes
│
├── project_manager/             # Project registration and prompt engine
│   ├── prompt_engine.py         #   System-prompt template
│   ├── scanner.py               #   Project scanning
│   ├── recommender.py           #   Tool recommendations
│   ├── config.py                #   Workspace config
│   ├── executor.py              #   Tool execution
│   └── git_status.py            #   Git status
│
├── chat_manager/                # Chat history and sessions
│   ├── manager.py               #   History manager
│   ├── session.py               #   Session model
│   ├── session_selector.py      #   Startup session picker
│   ├── settings.py              #   Per-user settings
│   ├── backend/  commands/  storage/
│
├── deploy/                      # The deployment scripts
│   ├── README.md                #   What the folder holds, and its contract
│   ├── deploy-torvalds.sh       #   The automated deployment script
│   └── tests/                   #   Eleven invariants, and the proof that they catch drifts
│
├── wiki/                        # The long-form documentation - a submodule of agent-torvalds.wiki.git
├── docs/                        # Documentation and proposals
├── investigate/                 # Investigation reports and proposals
├── tests/                       # Test suite
└── scripts/                     # The CI test gate and the HITL test scripts
```

The chat memory lives in `chat_manager/` alone: the legacy `agent_chat_memory.py` compatibility
layer was removed once the SQLite fallback made it unnecessary, so the manager is the only source of
a memory buffer and an in-memory buffer is the last resort.

> **Toolkits vs components.** The `*_toolkit.py` modules expose the functions the agent *calls*.
> The `components/` folder holds internal helpers that *support* the agent's infrastructure — the
> password prompter, the spinner controller, the event consumer, the TUI panes. They are not agent
> tools.

---

## The command registry

`components/command_registry.py` is the single source of truth for the interactive commands. It is
**pure data** — it never executes anything. Dispatch stays in the orchestrators, while the registry
describes *what exists* and *where it comes from*.

Because both orchestrators render `\help` from the same registry, the help screen cannot drift away
from the real behaviour. Feature flags (`hitl`, `chat_history`, `project_manager`, `mikrotik`,
`tui`) let one registry describe several runtime modes, so the help output is honest per mode.

---

## Multi-window TUI

`components/tui/` holds the panes of the multi-window console:

| Module | Pane |
|---|---|
| `tui_app.py` | The Rich application shell |
| `layout_manager.py` | Pane layout |
| `markdown_view.py` | Document/markdown viewer |
| `chat_history_view.py` | Chat history pane |
| `project_manager_view.py` | Project manager pane |
| `tool_selection_view.py` | Tool selection pane |
| `telemetry_view.py` | Telemetry/statistics pane |
| `progress_view.py` | Progress pane |
| `input_reader.py` | Input reading |
| `input_text.py` | The text of the command bar — what is on the screen of it, and where the cursor is |
| `hotkeys.py` | The table of the bindings — the keys of the command bar and the hot-keys of the panes |
| `pane_scroll.py` | The scroll of a pane, and the window that follows the work |
| `state_bridge.py` | Shared state bridge |
| `terminal_size.py` | The size of the terminal, asked for instead of believed |
| `log_routing.py` | Where the log of the TUI goes while the TUI owns the screen |
| `path_display.py` | The paths on the screen — the home of the operator is a `~` |

The **hot-keys are one table**, in `hotkeys.py` — the keys of the command bar and the hot-keys of
the panes live together, and the `\keys` screen is rendered from it. A key list that is a copy is a
copy that goes stale. The [TUI](TUI) page has the keys at a glance.

---

## Deployment

The `deploy/` folder holds the deployment scripts, and the script installs the whole stack in one
pass — the system packages, the Python virtual environment, Ollama with both models, the database
schema and a starter `.env`. It runs on a machine that does not have Python yet: the interpreter is
one of the things it installs.

The folder is guarded by eleven invariants and the proof that the harness catches eleven deliberate
drifts. The [Deployment](Deployment) page has the phases, the options and the contract.

## The wiki

The long-form documentation — this wiki — is its own repository
(`agent-torvalds.wiki.git`) and is carried in the project as a **submodule**, so the pages are
versioned next to the code they describe. A plain `git clone` leaves the directory empty;
`git clone --recurse-submodules` brings the pages with it.

## Statistics and telemetry

`components/stats_handler.py` collects per-request data — token usage, wall-clock timing, tool
invocations and errors — and `components/spinner_controller.py` manages the console spinner. The result is
rendered with Rich after each request and summarised by `\stats`.
