---
name: gemini-ask
description: Ask Google Gemini (via the agy CLI, 1M-token context) a question over many files or a very large document, or get a quick second opinion. Use when the user says /gemini-ask, asks what Gemini thinks, or when a question needs more context than is sensible to load into Claude (whole repo, long PDF text, big CSV/log).
---

# Ask Gemini

Read-only: Gemini can read files in the working folder but cannot write or run commands.

## Steps

1. Write the question with enough context to stand alone (Gemini has not seen this conversation).
2. Run from the folder that holds the material:
   ```bash
   echo "<question>" | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" ask [--files a,b,c] [--tier cheap|deep]
   ```
   - `--files` packs files into the prompt (up to ~3 MB). For bigger material, name the paths in the question and let Gemini read them from the folder.
   - `--tier cheap` for bulk summaries; `--deep` for hard reasoning.
   - PDFs: extract text first (pdftotext) and pass the .txt.
3. Exit 1 or an empty answer means no result; say so.
4. Check any claim that matters (numbers, file:line) before relying on it, and tell the user what came from Gemini.
