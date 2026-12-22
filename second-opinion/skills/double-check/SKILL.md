---
name: double-check
description: Ask an independent reviewer (set in the plugin config, OpenAI through Codex, Claude Opus or Gemini) a question, or to check a conclusion, analysis, or number before relying on it. Use when the user says /double-check or /second-opinion, asks "double-check this" or "what would another model say", or before acting on a conclusion that is costly to get wrong.
---

# Double-check

## 1. Pick the provider
Read `~/.claude/second-opinion/config.json` if it exists; `provider` is `openai`, `gemini`, or `claude` (used when the file is missing). A provider the user names in the request wins.

## 2. Prepare
Write the question so it stands alone (the reviewer has not seen this conversation): the claim or conclusion, the evidence, and the absolute paths of files to check. Do not tell the reviewer what answer you expect. Write it to `<run>/brief.md` with the Write tool, never inside a shell command: backticks and `$` in it would run. Use a new folder under the scratchpad for each review (`<run>`), so a background review never reads a later one's files.

## 3. Run
- **claude**: spawn the `second-opinion:reviewer` agent (`subagent_type: "second-opinion:reviewer"`) with that question.
- **gemini**: `"${CLAUDE_PLUGIN_ROOT}/bin/agy-run" ask [--files a,b] [--deep] < <run>/brief.md`. Exit 1 or an empty answer means no result. Exit 3 means the answer is usable but Gemini was blocked from an action (named on stderr): treat the result as possibly incomplete.
- **openai**: `"${CLAUDE_PLUGIN_ROOT}/bin/openai-run" ask [--file <path>]... < <run>/brief.md`. Run it with `run_in_background: true` (a review takes minutes), stdout to `<run>/answer.md`. Any nonzero exit or an empty file means no result (sign-in, usage limit, timeout, bad path): show the error, then fall back to **claude** and say so.

## 4. Use the result
Verify anything that matters before relying on it. Tell the user where you and the reviewer agree, where you disagree and why, and which reviewer ran.
