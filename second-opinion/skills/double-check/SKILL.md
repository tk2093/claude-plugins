---
name: double-check
description: Ask an independent reviewer (default Claude Opus in a fresh context) a question, or to check a conclusion, analysis, or number before relying on it. Use when the user says /double-check or /second-opinion, asks "double-check this" or "what would another model say", or before acting on a conclusion that is costly to get wrong.
---

# Double-check

## 1. Pick the provider
Read `~/.claude/second-opinion/config.json` if it exists; `provider` is `claude` (default when the file is missing), `gemini`, or `openai`. A provider the user names in the request wins.

## 2. Prepare
Write the question so it stands alone (the reviewer has not seen this conversation): the claim or conclusion, the evidence, and the absolute paths of files to check. Do not tell the reviewer what answer you expect.

## 3. Run
- **claude**: spawn the `second-opinion:reviewer` agent (`subagent_type: "second-opinion:reviewer"`) with that question.
- **gemini**: `echo "<question>" | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" ask [--files a,b] [--deep]`. Exit 1 or an empty answer means no result. Exit 3 means the answer is usable but Gemini was blocked from an action (named on stderr): treat the result as possibly incomplete.
- **openai**: not set up yet. Say so and fall back to claude.

## 4. Use the result
Verify anything that matters before relying on it. Tell the user where you and the reviewer agree, where you disagree and why, and which reviewer ran.
