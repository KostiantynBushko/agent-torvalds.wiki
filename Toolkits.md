# Toolkits

Torvalds is built from **toolkits** — folders under `toolkits/`, each exposing tools that the agent
calls. They are *not* agents themselves; they are the capability layer.

Every toolkit follows the same shape: a reusable library half (no LlamaIndex dependency where it
can be avoided) plus a thin adapter that exposes the functions to the agent.

---

## At a glance

| Toolkit | Path | What it does |
|---|---|---|
| **OS** | [`toolkits/os-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/os-toolkit/) | File-system browsing, read/write/move/delete, permissions, system info |
| **Linux** | [`toolkits/linux-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/linux-toolkit/) | Shell command execution with timeout and error handling |
| **Windows** | [`toolkits/windows-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/windows-toolkit/) | PowerShell command execution and system inspection |
| **Git** | [`toolkits/git-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/git-toolkit/) | init, add, commit, push, branches, changelog generation |
| **GitHub** | [`toolkits/github-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/github-toolkit/) | Full PR lifecycle — create, review, comment, merge, authentication |
| **APT** | [`toolkits/apt-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/apt-toolkit/) | Interactive package installation with sudo handling and multiple password methods |
| **Database** | [`toolkits/db-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/db-toolkit/) | SQL query execution for PostgreSQL and MySQL |
| **Excel** | [`toolkits/xlsx-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/xlsx-toolkit/) | Read, write and modify `.xlsx` workbooks |
| **Data Analysis** | [`toolkits/data-analysis-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/data-analysis-toolkit/) | Pandas-powered read, summarise, filter, aggregate, pivot |
| **Math** | [`toolkits/math-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/math-toolkit/) | Dependency-free numerical operations |
| **MikroTik RouterOS** | [`toolkits/MikroTik-RouterOS/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/MikroTik-RouterOS/) | Router inspection and configuration over SSH, with a gated write path |
| **Shodan** | [`toolkits/shodan-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/shodan-toolkit/) | Internet-exposure reconnaissance — host search, ports, DNS, honeypots |
| **MCP** | [`toolkits/mcp-toolkit/`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/toolkits/mcp-toolkit/) | Reaches any program that speaks the Model Context Protocol — the Unreal Engine Editor, a filesystem, a database |

Each has its own README with the full function reference — the **Path** column links to the
folder, and the folder's README is the reference. Two of them have an end-user guide as well:
the [MikroTik RouterOS Toolkit](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/mikrotik-toolkit.md)
and the [Shodan Toolkit](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/shodan-toolkit.md).

---

## OS Toolkit

Browse the file system (`ls`, `pwd`), create, read, write, move and delete files and directories,
check existence and permissions, and query system information.

Built on the **standard library only** — the reusable core package has no LlamaIndex imports and no
third-party dependency at all, so it also works as a plain library.

---

## Linux Toolkit

Execute shell commands with a timeout and structured error handling. Set environment variables,
capture stdout and stderr separately, and inspect the system.

---

## Windows PowerShell Toolkit

The Windows counterpart of the Linux toolkit — PowerShell execution, system inspection, and
registry/service queries.

---

## Git Toolkit

The full local Git workflow: initialise, stage, commit, push, create and switch branches, and
generate changelogs. Commits follow the repository's conventional style
(`feat:`, `fix:`, `docs:`, `refactor:`, `investigate:`).

---

## GitHub Toolkit

GitHub API integration and the complete Pull Request lifecycle — create a PR, list open ones, read
and review diffs, comment, and merge. Authentication comes from `GITHUB_TOKEN` or `gh`.

---

## APT Toolkit

Package resolution and installation on Debian-family systems, with sudo handling and several
password-entry methods (console, whiptail, and the interactive ones the OS provides).

---

## Database Toolkit

SQL execution against PostgreSQL and MySQL, with connections configured in
`db_toolkit_config.yaml`. Results are returned as structured rows rather than raw text.

---

## Excel XLSX Toolkit

Read a sheet as a list of dicts keyed by the header row, write a list of dicts to a new workbook,
and read or write individual cells.

```python
# Read a sheet as a list of dicts
rows = read_excel("report.xlsx", "Sheet1")

# Write a list of dicts to a new workbook
write_excel("out.xlsx", rows, "Sheet1")

# Read a single cell
value = read_cell("report.xlsx", "Sheet1", "A1")
```

---

## Data Analysis Toolkit

Pandas-powered analysis of tabular data — reading, summarising, filtering, aggregating and
pivoting — exposed as agent tools.

---

## Math Toolkit

A small, dependency-free mathematics toolkit offering fourteen everyday numerical operations:
arithmetic, roots, trigonometry, logarithms, factorials and more.

---

## MikroTik RouterOS Toolkit

Inspect and configure MikroTik routers over SSH, with a safety model that classifies, confirms and
gates every write.

Two protocol traps are handled explicitly:

1. **The MikroTik SSH server allocates no pseudo-tty.** Multi-line commands "will fail" per
   MikroTik's own manual, so the toolkit sends **exactly one single-line command** per call and
   rejects `;`, `&&`, `|` and newlines.
2. **RouterOS is a stateful interactive CLI.** Completion is signalled by the **prompt**
   (`[admin@MikroTik] /ip/route>`, and `<SAFE>` in safe mode) — not by EOF and not by a timer.

Writes are risk-classified. High and critical changes require Human-in-the-Loop approval, a
critical change takes an automatic `/export` backup first, and host-key verification is enforced
(TOFU on first contact, a mismatch is always an error).

The recommended stack is `asyncssh` for transport plus `pydantic` v2 for config and result models.

---

## Shodan Toolkit

A wrapper around the Shodan command-line interface, exposing internet-exposure data to the agent:
host search, port and product statistics, DNS records, honeypot detection and trend analysis.
Requires `SHODAN_API_KEY`.
