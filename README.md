# claude-plugins

Taher's personal Claude Code plugin marketplace (`taher-plugins`) and user-level Claude config.

- `second-opinion/` — independent reviews (Opus by default; Gemini and OpenAI as optional providers). See its README.
- `user/CLAUDE.md` — user-level rules for every project. `~/.claude/CLAUDE.md` is a symlink to it.

New machine:
```bash
git clone https://github.com/tk2093/claude-plugins.git ~/Projects/dev/claude-plugins
ln -sf ~/Projects/dev/claude-plugins/user/CLAUDE.md ~/.claude/CLAUDE.md
```
then follow `second-opinion/README.md` "Install on a new machine".
