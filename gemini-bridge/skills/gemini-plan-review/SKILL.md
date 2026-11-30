---
name: gemini-plan-review
description: Have Google Gemini (via the agy CLI) stress-test a plan, design, or decision before acting on it, then fold valid points back in. Use when the user says /gemini-plan-review, asks Gemini to check a plan, or before ExitPlanMode on a plan that touches several files, production data, or money.
---

# Gemini plan review

## Steps

1. Find the plan: the current plan file, a doc the user named, or the plan written in this conversation (save it to a scratch file if it only exists in chat).
2. Brief Gemini in a few lines: the goal, constraints the user set, and decisions already made by the user (tell Gemini not to re-argue those).
3. Run from the project root:
   ```bash
   echo "<brief>" | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" plan-review --files <plan-file>[,<key file>,...]
   ```
   Use `--deep` for architecture, money or irreversible work.
4. Exit 1 or an empty answer means no review happened; say so.
5. For each point decide: adopt (change the plan), reject (one-line reason), or ask the user (only if it is truly their call). Edit the plan with adopted points.
6. Tell the user in a few lines what changed because of Gemini and what you rejected.
