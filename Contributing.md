# Contributing

Contributions are welcome.

---

## Ground rules

1. Follow the existing code style and conventions.
2. Add appropriate tests for new features.
3. Update documentation for any new functionality.
4. Ensure backward compatibility where possible.
5. Submit pull requests with clear descriptions.

---

## The wiki is a submodule

This wiki is its own repository — `agent-torvalds.wiki.git` — and it is carried in the project as a
**submodule** at `wiki/`. The pages are therefore versioned next to the code they describe, and a
change to a page is a change to the submodule.

To work on a page:

```bash
git submodule update --init wiki      # once, on a fresh clone
cd wiki
git checkout -b docs/<topic>
# ...edit the pages...
git commit -am "docs: <what changed>"
git push origin docs/<topic>
```

Then open a pull request **against the wiki repository**, and the submodule pointer in the main
repository is updated separately. The wiki's own pages link to each other by name — `](Home)`,
`](Toolkits)` — which works on the wiki site and inside the submodule alike.

## Branching

Work on a feature branch, never directly on `master`:

```bash
git fetch origin
git checkout master
git pull --ff-only origin master
git checkout -b feature/<topic>
```

Branch names follow the pattern `feature/<topic>`, `fix/<topic>`, `docs/<topic>` or
`investigate/<topic>`.

Keep the branch current with `master` before opening the pull request:

```bash
git fetch origin
git merge origin/master
```

---

## Commit messages

The repository uses [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use for |
|---|---|
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `docs:` | Documentation only |
| `refactor:` | A change that neither fixes a bug nor adds a feature |
| `chore:` | Maintenance — dependencies, tooling, housekeeping |
| `test:` | Tests only |
| `investigate:` | An investigation and its findings |
| `ci:` | CI configuration |

The scope is optional:

```
feat: add MikroTik RouterOS toolkit
fix: make Human-in-the-Loop actually work (round-trip via the workflows HITL mechanism) (#20)
docs: record the Claude purge and the SHA refresh in the development rules (#60)
```

The history is **squash-merged**, so the pull-request title becomes the final commit subject.

---

## Pull requests

| Guideline | Detail |
|---|---|
| One topic per PR | Keep the change focused |
| Reference the issue | `(#NN)` in the title or the body |
| Show the diff first | Never commit or push without explicit approval |
| Update the docs | The wiki and `README.md` should reflect the change |
| Keep the history clean | No unrelated reformatting in the same commit |

---

## Tests

```bash
pytest
```

The CI gate and the known-failure baseline are documented in
[`docs/ci.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/docs/ci.md).

The dependency set is pinned in `requirements-ci.lock` for a reproducible CI environment.

---

## The agent's own development workflow

Torvalds can modify its own codebase, and the rules for that are recorded in
[`DEVELOPMENT_RULES.md`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/DEVELOPMENT_RULES.md).

The short version:

1. **The agent works in the working copy it is running in** — there is no separate clone any more.
2. **It owns a branch per task** — the work is reviewable, and it reaches `master` through a pull
   request or through the operator merging the branch.
3. **A commit or a push needs the operator's approval** — the agent shows the diff and asks first.
4. **The rules persist** — they live in committed source, so they survive across sessions.

Before finishing:

```bash
cd /path/to/agent-torvalds
git status --short          # the agent's work, on its own branch
git diff --stat             # the summary shown to the operator before a commit
```

---

## Documentation

| Where | What goes there |
|---|---|
| `README.md` | The main reference — features, installation, configuration, usage |
| `docs/` | Focused guides: CI, Ollama setup, the MikroTik and Shodan toolkits, proposals |
| `investigate/` | Investigation reports and proposals |
| `wiki/` | The GitHub wiki — see the [Home](Home) page for the page map |
| `CHANGELOG.md` | The version history |
| `DEVELOPMENT_RULES.md` | The development workflow and its history |

---

## License

This project is licensed under the **MIT License**. See
[`LICENSE`](https://github.com/KostiantynBushko/agent-torvalds/blob/master/LICENSE).

---

## Support

For issues, questions or feature requests, please open an issue in the repository.
