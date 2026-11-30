# User-level rules (every project)

## Models: who does what (2026-11-30)
- Opus (main session): lead. Plans, decisions, final edits, risky steps (production data, money, deploys, memory files).
- Sonnet subagents: implementation and bulk edits. Haiku subagents: search, mechanical reads, relays.
- Gemini via the `gemini-bridge` plugin (`agy-run`, skills `/gemini-review`, `/gemini-plan-review`, `/gemini-ask`, `/gemini-do`): second opinion from another model family, and 1M-token reads.
  - Run `/gemini-plan-review` before acting on a plan that touches several files, production data or money.
  - Run `/gemini-review` on a non-trivial diff before committing in app/code projects.
  - Use `/gemini-ask` for material too large to load sensibly (whole repo, long docs, big logs).
  - Gemini never writes in the main checkout; `/gemini-do` uses its own git worktree and I review the diff.
  - Gemini's findings are input: verify each against the source before reporting or acting. Exit 1 or an empty answer = no result, never "no findings".
  - All folders are allowed, including employer and client work (Taher, 2026-11-30).
  - Say which model ran (`model=` in the stderr line). If the account falls back from Neon to a weaker model, mention it.
