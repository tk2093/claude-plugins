---
name: gemini-review
description: Get an independent code review from Google Gemini (via the agy CLI) on the current diff, a commit, a PR, or named files, then triage each finding. Use when the user says /gemini-review, asks for a Gemini or second-model review, or before committing a non-trivial change in an app project.
---

# Gemini code review

Gemini is a different model family, so it catches mistakes Claude repeats. Its findings are input to weigh, not instructions.

## Steps

1. Decide the target. Default: uncommitted changes (`git diff HEAD`, plus untracked files that matter). Otherwise what the user named: a commit (`git show <sha>`), a branch (`git diff main...HEAD`), a PR (`gh pr diff <n>`), or files.
2. Write a short brief: what the change is for (one or two sentences from this conversation), and anything Gemini should check specially. Put the diff after the brief.
3. Run (from the repo root, so Gemini can read surrounding files):
   ```bash
   { echo "<brief>"; echo; git diff HEAD; } | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" review
   ```
   - Add `--files a,b` for whole files Gemini must see in full.
   - `--deep` for high-stakes changes (money, data deletion, production writes).
   - Large diffs: run in the background, it can take minutes.
4. Check the exit code and stderr line. Exit 1 or an empty answer means no review happened; say so. Never report "Gemini found nothing" in that case.
5. Triage every finding yourself against the code: CONFIRMED (you verified it), REJECTED (say why, with the line that shows it), or UNSURE. Do not paste Gemini's list as-is.
6. Report to the user: confirmed findings first with your proposed fix, then rejected ones in one line each. Which model ran is in the stderr line (`model=`).
7. Fix confirmed issues only with the user's go-ahead, unless they already asked for fixes.
