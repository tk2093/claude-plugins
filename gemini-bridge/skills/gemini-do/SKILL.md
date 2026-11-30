---
name: gemini-do
description: Delegate a self-contained coding task to Google Gemini (via the agy CLI) in its own git worktree, then review its diff before anything merges. Use when the user says /gemini-do or asks Gemini to build, fix, or try something.
---

# Delegate to Gemini

Gemini never writes in the main checkout. The wrapper refuses role `do` outside a linked worktree.

## Steps

1. Make sure the task is self-contained: clear goal, files involved, how to check it (test command), what not to touch.
2. Create a worktree from the current branch:
   ```bash
   git worktree add ../<repo>-gemini-<short> -b gemini/<short>
   ```
3. Run from inside the worktree (background for anything longer than a minute):
   ```bash
   cd ../<repo>-gemini-<short> && echo "<task>" | "${CLAUDE_PLUGIN_ROOT}/bin/agy-run" do [--deep]
   ```
4. Review the result yourself: `git -C <worktree> diff`, run the tests there. Treat it like a PR from someone else.
5. Report to the user: what Gemini changed, whether tests pass, problems you found. Merge into the main branch only with the user's OK; otherwise leave the branch and say where it is.
6. Clean up when done: `git worktree remove <path>` and delete the branch if not merged and not wanted.
