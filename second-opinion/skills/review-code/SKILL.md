---
name: review-code
description: Get an independent code review of the current diff, a commit, a branch, a PR, or named files (default reviewer: Claude Opus in a fresh context), then triage each finding. Use when the user says /review-code or asks for a second-opinion code review, and before committing a non-trivial change in an app or code project.
---

# Review code

## 1. Pick the provider
Read `~/.claude/second-opinion/config.json` if it exists; `provider` is `claude` (default when the file is missing), `gemini`, or `openai`. A provider the user names in the request wins.

## 2. Prepare
- Target: default is uncommitted changes (`git diff HEAD`, plus untracked files that matter). Otherwise what the user named: `git show <sha>`, `git diff main...HEAD`, `gh pr diff <n>`, or files.
- Write the target's diff to a scratch file, e.g. `git diff HEAD > <scratchpad>/review.diff` (or `git show <sha>`, `git diff main...HEAD`, `gh pr diff <n>`).
- List new untracked files that belong to the change (`git status --short`); they are not in `git diff`.
- Brief: what the change is for (one or two sentences), what to check specially, and the repo root.

## 3. Run
- **claude**: spawn the `second-opinion:reviewer` agent (`subagent_type: "second-opinion:reviewer"`). Prompt = brief + "Review the diff in <absolute path to review.diff>. New untracked files to read in full: <paths or none>. The repo is at <root>; read the changed files in full and search for their callers as needed."
- **gemini**: `{ echo "<brief>"; echo; cat <scratchpad>/review.diff; } | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" review [--files <untracked files>]` from the repo root (`--deep` for money, deletion, production writes). Exit 1 or an empty answer means no review happened. Exit 3 means the answer is usable but Gemini was blocked from an action (named on stderr): treat the result as possibly incomplete.
- **openai**: not set up yet. Say so and fall back to claude.

## 4. Triage
Check every finding against the code yourself: CONFIRMED, REJECTED (why, with the line that shows it), or UNSURE. Report confirmed findings first with the proposed fix, then rejected ones in one line each, and which reviewer ran. Fix only with the user's go-ahead unless they already asked for fixes.
