# second-opinion

Independent reviews for Claude Code: plans before acting, code before committing, conclusions before relying on them. The reviewer never sees the author's conversation, only the work and a short brief.

## Pieces

| Piece | What it does |
|---|---|
| `/review-plan` | Review a plan or design; Claude folds valid points in. |
| `/review-code` | Review a diff, commit, branch, PR or files; Claude triages each finding. |
| `/double-check` | Check a question, conclusion or number. |
| `reviewer` agent | Claude Opus, fresh context, Read + read-only Bash (enforced by its instructions). The default reviewer. |
| `bin/agy-run` | Gemini provider through Google's Antigravity CLI (`agy`). Ready, not used by default. |

## Choosing the reviewer

`~/.claude/second-opinion/config.json` (copy `config.example.json`):

```json
{ "provider": "claude" }
```

| provider | Status | Reviewer |
|---|---|---|
| `claude` | default | `second-opinion:reviewer` agent on Opus |
| `gemini` | ready, needs model access | `agy-run` (see below) |
| `openai` | slot only | not built yet; skills fall back to claude |

A user can also name a provider per request ("review this with Gemini").

## Gemini provider (agy-run)

Status 2026-12-03: agy works on a personal Google AI Pro account but only offers free-tier models (Hydrogen, 3.8 Flash). Neon and Carbon have zero free API quota; they need a paid (billing-enabled) Gemini API key.

- Roles `ask`, `review`, `plan-review` are read-only: per-call settings `{"permissions":{"deny":["write_file(*)","edit_file(*)","command(*)"]}}` plus `--sandbox` (tested). Role `do` only runs inside a linked git worktree.
- Picks the first model the account can use from tiers in `~/.claude/second-opinion/gemini.json` (copy `gemini.example.json`).
- Empty answer or non-SUCCESS status exits 1, so "no result" is never read as "no findings" (agy headless soft-denies tools with exit 0).
- Runs log to `~/.claude/second-opinion/gemini-runs.jsonl`.
- To use a paid API key later: store it in the macOS Keychain (`security add-generic-password -a "$USER" -s gemini-bridge-api-key -w`), then add API-provider support to agy-run: per call `--settings '{"modelProvider":"gemini"}'` with `GEMINI_API_KEY` read from the Keychain (tested to reach the API on 2026-12-03).

Install agy: `curl -fsSL https://antigravity.google/cli/install.sh | bash`, then run `agy` once to sign in.

## Adding OpenAI later

Add `bin/openai-run` with the same contract as agy-run (task on stdin, `--files`, read-only by default, answer on stdout, exit 1 on any failure), likely wrapping the Codex CLI in non-interactive mode with a read-only sandbox. Then replace the "not set up yet" lines in the three skills.

## Install on a new machine

```bash
claude plugin marketplace add ~/Projects/dev/claude-plugins
claude plugin install second-opinion@taher-plugins --scope user
```

## Changing the plugin

The installed copy lives in `~/.claude/plugins/cache/taher-plugins/second-opinion/<version>/`. After editing, bump `version` in `.claude-plugin/plugin.json`, then `claude plugin marketplace update taher-plugins && claude plugin update second-opinion@taher-plugins`.
