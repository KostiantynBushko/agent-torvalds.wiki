# Database

Torvalds uses PostgreSQL for chat memory and session management. The MySQL connection in
`db_toolkit_config.yaml` is only there for the database *toolkit* — the agent's own state lives in
PostgreSQL.

The pages of this wiki: [Home](Home) · [Installation](Installation) · [Deployment](Deployment) ·
[Configuration](Configuration) · [Toolkits](Toolkits) · [Usage](Usage) · [TUI](TUI) · [Architecture](Architecture) ·
[Database](Database) · [Contributing](Contributing)

The schema itself is
[`setup_postgres_db.sql`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/setup_postgres_db.sql),
and the connection settings are in
[`db_toolkit_config.yaml`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/db_toolkit_config.yaml).

---

## The two databases

| Database | Purpose |
|---|---|
| `llama_index_db` | The agent's own state — chat memory, users, sessions |
| `postgres` | The default maintenance database; it holds no application tables |

---

## The schema

Three tables in the `public` schema of `llama_index_db`:

### `users`

| Column | Type | Notes |
|---|---|---|
| `user_id` | `text` | **Primary key** |
| `username` | `text` | **Unique**, not null |
| `backend_type` | `text` | not null |
| `chat_token_limit` | `integer` | not null |
| `created_at` | `timestamp` | |
| `updated_at` | `timestamp` | |

Referenced by `chat_sessions` with `ON DELETE CASCADE`.

### `chat_sessions`

| Column | Type | Notes |
|---|---|---|
| `session_id` | `text` | **Primary key** |
| `user_id` | `text` | **Foreign key** → `users.user_id`, cascades on delete |
| `session_name` | `text` | not null |
| `session_type` | `text` | not null, checked |
| `chat_key` | `text` | **Unique** |
| `session_metadata` | `text` | |
| `created_at` / `updated_at` | `timestamp` | |
| `is_active` | `boolean` | |

The `session_type` check constraint restricts the value to `general`, `project` or `custom`.

### `chatstore`

The LlamaIndex `PostgresChatStore` table — the message store itself.

| Column | Type | Notes |
|---|---|---|
| `id` | `integer` | **Primary key**, serial |
| `key` | `varchar` | **Unique**, not null |
| `value` | `json[]` | The stored messages |

---

## Inspecting it

```bash
# list the databases
psql -h 127.0.0.1 -U postgres -l

# list the tables
psql -h 127.0.0.1 -U postgres -d llama_index_db -c "\dt"

# describe one
psql -h 127.0.0.1 -U postgres -d llama_index_db -c "\d chat_sessions"

# row counts
psql -h 127.0.0.1 -U postgres -d llama_index_db -c \
  "SELECT 'users' t, count(*) FROM users
   UNION ALL SELECT 'chat_sessions', count(*) FROM chat_sessions
   UNION ALL SELECT 'chatstore', count(*) FROM chatstore;"
```

---

## Bootstrap

`setup_postgres_db.sql` creates the role, the database, the grants and the extensions
(`pgvector`, `pg_trgm`):

```bash
psql -h 127.0.0.1 -U postgres -f setup_postgres_db.sql
```

The database name, owner and credentials are set there, and the same values must match
`db_toolkit_config.yaml` and the chat-history backend configuration.

---

## Sqitch migrations

> The migration system lives on the `feature/sqitch-database-migrations` branch.

[_sqitch](https://sqitch.org/) manages the schema as a series of dependency-aware, reversible
changes. It complements `setup_postgres_db.sql` — the bootstrap still creates the *database*, while
Sqitch manages its *schema*.

### Layout

```
agent-torvalds/
├── .sqitch/
│   └── config          # Sqitch configuration
├── sqitch.conf         # Target and default-target settings
├── deploy/             # Forward deployment scripts
│   ├── users.sql
│   └── chat_sessions.sql
├── revert/             # Rollback scripts (one per deploy)
│   ├── users.sql
│   └── chat_sessions.sql
├── verify/             # Verification scripts
│   ├── users.sql
│   └── chat_sessions.sql
└── setup_postgres_db.sql  # Bootstrap script (unchanged)
```

Every change needs **three** scripts: `deploy/` applies it, `revert/` undoes it, and `verify/`
proves it is in place.

### Configuration

`sqitch.conf` points at the `llama_index_db` database:

```ini
[sqitch]
project = agent-torvalds
top = RDBD::PostgreSQL

[target db]
rdbms = postgresql
dsn = db:llama_index_db
user = llama
password = llama
host = 127.0.0.1
port = 5432

[deploy]
default_target = db

[verify]
default_target = db

[revert]
default_target = db
```

### Installing

```bash
# Ubuntu/Debian
sudo apt install sqitch

# or via CPAN
cpan install App::Sqitch

# or via Homebrew (macOS)
brew install sqitch
```

### The workflow

```bash
sqitch init                       # create .sqitch/ and sqitch.conf
sqitch add users                  # create deploy/users.sql, revert/, verify/
sqitch add chat_sessions          # and the next one

sqitch deploy                     # apply everything pending
sqitch deploy --verify            # apply and verify
sqitch verify                     # check the deployed state
sqitch status                     # what is deployed, what is pending
sqitch revert --to <revision>     # roll back
```

Each deployment is recorded in a `sqitch` metadata table, so the database itself knows which
revisions are applied. Deployments are transactional: a failure rolls the whole change back.

> **Note.** The `deploy/users.sql` script on the branch creates the `users` table with an `id SERIAL`
> primary key, while the table already present in `llama_index_db` uses `user_id` as its primary
> key. If you are adopting Sqitch on an existing database, reconcile the two definitions first —
> otherwise the deploy will fail on the existing table.

---

## Configuration reference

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

The chat-history backend uses the `llama` role against `llama_index_db` — that is what
`sqitch.conf` targets as well.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `relation "users" does not exist` | The schema was never created | Run `setup_postgres_db.sql`, or `sqitch deploy` |
| `database "llama_index_db" does not exist` | The database was never created | Run the bootstrap script as `postgres` |
| `permission denied for schema "public"` | The role lacks grants | Re-run the grant section of `setup_postgres_db.sql` |
| Chat history is empty after a restart | The backend points at the wrong database | Check the `llama_index_db` connection settings |
| `sqitch: no such database` | `dsn` in `sqitch.conf` does not match | Set `dsn = db:llama_index_db` |
