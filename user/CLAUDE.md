# User-level rules (every project)

## Models: who does what (2026-12-03)
Claude models only for now. Gemini / OpenAI are optional providers in the `second-opinion` plugin, off until Taher has access to their stronger models.

- Opus (main session): lead. Plans, decisions, final edits, risky steps (production data, money, deploys, memory files).
- Sonnet subagents: implementation and bulk edits. Haiku subagents: search, mechanical reads, relays.
- Reviewer: the `second-opinion` plugin, default provider Claude Opus in a fresh context (`second-opinion:reviewer` agent, read-only).
  - `/review-plan` before acting on a plan that touches several files, production data or money.
  - `/review-code` on a non-trivial diff before committing in app/code projects.
  - `/double-check` before relying on a conclusion or number that is costly to get wrong.
  - Reviewer findings are input: verify each against the source before reporting or acting. A failed or empty review = no review, never "no findings".
  - Say which reviewer ran. Provider is set in `~/.claude/second-opinion/config.json` (`claude` | `gemini` | `openai`).
  - All folders are allowed, including employer and client work (Taher, 2026-11-30).
