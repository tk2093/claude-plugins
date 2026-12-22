---
name: review-code
description: Get an independent code review of the current diff, a commit, a branch, a PR, or named files (reviewer set in the plugin config, OpenAI through Codex, Claude Opus or Gemini), then triage each finding. Use when the user says /review-code or asks for a second-opinion code review, and before committing a non-trivial change in an app or code project.
---

# Review code

## 1. Pick the provider
Read `~/.claude/second-opinion/config.json` if it exists; `provider` is `openai`, `gemini`, or `claude` (used when the file is missing). A provider the user names in the request wins.

## 2. Prepare
- Target: default is uncommitted changes (`git diff HEAD`, plus untracked files that matter). Otherwise what the user named: `git show <sha>`, `git diff main...HEAD`, `gh pr diff <n>`, or files.
- Write the target's diff to a scratch file, e.g. `git diff HEAD > <run>/review.diff` (or `git show <sha>`, `git diff main...HEAD`, `gh pr diff <n>`).
- List new untracked files that belong to the change (`git status --short`); they are not in `git diff`.
- Brief: what the change is for (one or two sentences), what to check specially, and the repo root. Write it to `<run>/brief.md` with the Write tool, never inside a shell command: backticks and `$` in it would run. Use a new folder under the scratchpad for each review (`<run>`), so a background review never reads a later one's files.

## 3. Run
- **claude**: spawn the `second-opinion:reviewer` agent (`subagent_type: "second-opinion:reviewer"`). Prompt = brief + "Review the diff in <absolute path to review.diff>. New untracked files to read in full: <paths or none>. The repo is at <root>; read the changed files in full and search for their callers as needed."
- **gemini**: `cat <run>/brief.md <run>/review.diff | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" review [--files <untracked files>]` from the repo root (`--deep` for money, deletion, production writes). Exit 1 or an empty answer means no review happened. Exit 3 means the answer is usable but Gemini was blocked from an action (named on stderr): treat the result as possibly incomplete.
- **openai**: `"${CLAUDE_PLUGIN_ROOT}/bin/openai-run" review --file <run>/review.diff [--file <untracked file>]... < <run>/brief.md` from the repo root. Run it with `run_in_background: true` (a review takes minutes), stdout to `<run>/answer.md`. Any nonzero exit or an empty file means no result (sign-in, usage limit, timeout, bad path): show the error, then fall back to **claude** and say so.

## 4. Triage
Check every finding against the code yourself: CONFIRMED, REJECTED (why, with the line that shows it), or UNSURE. Report confirmed findings first with the proposed fix, then rejected ones in one line each, and which reviewer ran. Fix only with the user's go-ahead unless they already asked for fixes.
