# User-level rules (every project)

## Models: who does what (2026-12-21)
Claude models do the work; OpenAI reviews it through the `second-opinion` plugin. Gemini is an optional provider there, off until Taher has access to its stronger models.

- Opus (main session): lead. Plans, decisions, final edits, risky steps (production data, money, deploys, memory files).
- Sonnet subagents: implementation and bulk edits. Haiku subagents: search, mechanical reads, relays.
- Reviewer: the `second-opinion` plugin, provider `openai`: GPT-6.3 Astra at high effort through the Codex CLI (read-only, Taher's ChatGPT account). When it is not available (usage limit, sign-in, any failure), always use Claude Opus 5.6 at high effort right away (`second-opinion:reviewer` agent) and say so; do not wait for the limit to reset (Taher, 2026-12-23).
  - `/review-plan` before acting on a plan that touches several files, production data or money.
  - `/review-code` on a non-trivial diff before committing in app/code projects.
  - `/double-check` before relying on a conclusion or number that is costly to get wrong.
  - Reviewer findings are input: verify each against the source before reporting or acting. A failed or empty review = no review, never "no findings".
  - Say which reviewer ran. Provider is set in `~/.claude/second-opinion/config.json` (`claude` | `gemini` | `openai`), OpenAI model and effort in `openai.json` beside it.
  - All folders are allowed, including employer and client work (Taher, 2026-11-30).
