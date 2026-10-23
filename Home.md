# Agentctl

**One menu for every Claude & Codex session** — start a new one in any project, or fuzzy-search and resume an old one (with a transcript preview). A terminal TUI (`agentctl`).

```bash
brew install --cask roypadina/tap/agentctl
```

```bash
agentctl        # New-session menu (default)
agentctl -r     # Resume menu
```

## Pages

- **[Installation](Installation)** — Homebrew, npm, from source, requirements, upgrade/uninstall.
- **[Commands](Commands)** — `agentctl`, `-r`, subcommands, and every keyboard shortcut.
- **[Configuration](Configuration)** — the TOML config: groups, tools, IDE keybinds.
- **[Architecture](Architecture)** — how it finds, decodes, and resumes sessions; the core/cli split.
- **[FAQ & Troubleshooting](FAQ)** — the `⚠` cwd warning, Codex, privacy, "why not tmux".
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## What it does

- **New** — pick a project directory (grouped, frecency-sorted, fuzzy-filtered) and launch your agent there. Open it in your IDE first, in tmux, after a `git pull`, or make a brand-new directory on the fly.
- **Resume** — fuzzy-search every Claude Code session by name, path, or **full transcript text**, preview the conversation, **recap** it with one keystroke (a cached AI summary), and resume it in its original working directory.

It's **local-only** — it reads `~/.claude/` and your configured project folders, and runs no network calls of its own.

## Support

If agentctl saves you clicks and tab-hunting, you can support its development — it's optional and always appreciated.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)

---

Repo: [github.com/roypadina/agentctl](https://github.com/roypadina/agentctl) · MIT © Roy Padina · [Support on Ko-fi ☕](https://ko-fi.com/roypadina)
