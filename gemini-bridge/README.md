# gemini-bridge

Use Google Gemini, through the Antigravity CLI (`agy`), as a second model from Claude Code.

## What it gives Claude

| Piece | What it does |
|---|---|
| `bin/agy-run` | The one wrapper. Roles `ask`, `review`, `plan-review` (read-only) and `do` (writes, linked git worktree only). Picks the best model the account has, packs files into a temp TASK.md, checks the result status, logs every run. |
| `/gemini-review` | Independent review of a diff, commit, PR or files; Claude triages each finding. |
| `/gemini-plan-review` | Stress-test a plan before acting; Claude folds valid points in. |
| `/gemini-ask` | Big-context question (1M tokens) or quick second opinion. |
| `/gemini-do` | Delegate a self-contained task to Gemini in its own worktree; Claude reviews the diff. |
| `gemini` agent | Haiku relay that runs Gemini in the background and returns its answer verbatim. |

## How the safety works

- Read-only roles pass per-call settings `{"permissions":{"deny":["write_file(*)","edit_file(*)","command(*)"]}}` plus `--sandbox`. Gemini can read the folder but every write and shell command is denied. Tested 2026-11-30.
- `do` refuses unless the current folder is a linked git worktree, never the main checkout.
- An empty answer or any status other than SUCCESS exits 1, so "no result" is never mistaken for "no findings". agy headless soft-denies unapprovable tools with exit 0, which is why this matters.
- No `--dangerously-skip-permissions`, ever.

## Models

Tiers in `~/.claude/gemini-bridge/config.json` (copy `config.example.json`): `default` (Neon first), `deep` (Carbon first), `cheap` (Hydrogen/Flash). The first slug the account can use wins; the account's list comes from `agy models`, cached 6 h in `~/.claude/gemini-bridge/models.txt`.

## Files outside the repo

- `~/.local/bin/agy-run` symlink to `bin/agy-run`.
- `~/.claude/gemini-bridge/runs.jsonl` one line per run (role, model, status, seconds, token usage).
- agy itself: `~/.local/bin/agy`, config `~/.gemini/antigravity-cli/`, sign-in in the macOS Keychain.

## Install on a new machine

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy            # sign in with Google once
claude plugin marketplace add ~/Projects/dev/claude-plugins
claude plugin install gemini-bridge@taher-plugins --scope user
ln -sf ~/Projects/dev/claude-plugins/gemini-bridge/bin/agy-run ~/.local/bin/agy-run
```

## Changing the plugin

The installed copy lives in `~/.claude/plugins/cache/taher-plugins/gemini-bridge/<version>/`. After editing this repo, bump `version` in `.claude-plugin/plugin.json`, then `claude plugin marketplace update taher-plugins && claude plugin update gemini-bridge@taher-plugins`. The `~/.local/bin/agy-run` symlink points at the repo, so wrapper edits apply at once.
