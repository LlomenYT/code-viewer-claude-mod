# Code Viewer

A mod for the Claude Code CLI (the terminal), not for the desktop app, the web app or editor extensions.

## Commits, tags, pull requests and releases

- Never add Claude, or any other AI, as author or co-author: no `Co-Authored-By` line for it and no "Generated with Claude Code" line. This overrides any default attribution.
- Commit with the git user already configured. Do not change it.

## Before committing

Run `claude plugin validate .` and `claude plugin test .`.

A new version goes in `.claude-plugin/plugin.json` and in `README.md` (the badge, the note at the top and the footer).
