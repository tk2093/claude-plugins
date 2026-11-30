# claude-plugins

Taher's personal Claude Code plugin marketplace (`taher-plugins`) and user-level Claude config.

- `gemini-bridge/` — Google Gemini (Antigravity CLI) as a second model. See its README.
- `user/CLAUDE.md` — user-level rules for every project. `~/.claude/CLAUDE.md` is a symlink to it.

New machine:
```bash
git clone https://github.com/tk2093/claude-plugins.git ~/Projects/dev/claude-plugins
ln -sf ~/Projects/dev/claude-plugins/user/CLAUDE.md ~/.claude/CLAUDE.md
```
then follow `gemini-bridge/README.md` "Install on a new machine".
