---
name: review-plan
description: Get an independent review of a plan, design, or decision before acting on it (default reviewer: Claude Opus in a fresh context), then fold valid points back in. Use when the user says /review-plan or asks for a second opinion on a plan, and before acting on a plan that touches several files, production data, or money.
---

# Review a plan

## 1. Pick the provider
Read `~/.claude/second-opinion/config.json` if it exists; `provider` is `claude` (default when the file is missing), `gemini`, or `openai`. A provider the user names in the request wins.

## 2. Prepare
- The plan must be in a file: the plan file, a doc the user named, or write the in-chat plan to a scratch file.
- Brief (a few lines): the goal, constraints, decisions the user already made (not to be re-argued), and the key files the reviewer should check claims against.

## 3. Run
- **claude**: spawn the `second-opinion:reviewer` agent (Agent tool, `subagent_type: "second-opinion:reviewer"`). Prompt = brief + "Review the plan in <absolute path>. Check its claims against <files>." Run it in the background if you have other work meanwhile.
- **gemini**: `echo "<brief>" | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" plan-review --files <plan>[,<key files>]` (add `--deep` for high stakes). Exit 1 or an empty answer means no review happened. Exit 3 means the answer is usable but Gemini was blocked from an action (named on stderr): treat the result as possibly incomplete.
- **openai**: not set up yet. Say so and fall back to claude.

## 4. Use the result
For each point: adopt (edit the plan), reject (one-line reason with evidence), or ask the user (only if it is truly their call). Tell the user briefly what changed because of the review, what you rejected, and which reviewer ran.
