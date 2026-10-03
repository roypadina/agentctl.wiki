# Agentctl

**One menu for every Claude & Codex session** — start a new one in any project, or fuzzy-search and resume an old one (with a transcript preview). A terminal TUI (`agentctl`) **and** a native macOS menu-bar GUI, sharing one config.

```bash
brew install --cask roypadina/tap/agentctl
```

```bash
agentctl        # New-session menu (default)
agentctl -r     # Resume menu
```

## Pages

- **[Installation](Installation)** — Homebrew, from source, requirements, Gatekeeper, upgrade/uninstall.
- **[Commands](Commands)** — `agentctl`, `-r`, subcommands, and every keyboard shortcut.
- **[Configuration](Configuration)** — the shared TOML: groups, tools, IDE keybinds, GUI/terminal, hotkey.
- **[GUI](GUI)** — the menu-bar app: tabs, details + recap, transcript preview, Settings editor, global hotkey.
- **[Architecture](Architecture)** — how it finds, decodes, and resumes sessions; the core/cli split.
- **[FAQ & Troubleshooting](FAQ)** — Gatekeeper, the `⚠` cwd warning, Codex, privacy, "why not tmux".

## What it does

- **New** — pick a project directory (grouped, frecency-sorted, fuzzy-filtered) and launch your agent there. Open it in your IDE first, in tmux, after a `git pull`, or make a brand-new directory on the fly.
- **Resume** — fuzzy-search every Claude Code session by name, path, or **full transcript text**, preview the conversation, **recap** it with one keystroke (a cached AI summary), and resume it in its original working directory.

Formerly **AgentCliMenu** (and before that ClaudeMenu) — renamed to agentctl; see the [FAQ](FAQ#was-this-called-agentclimenu--claudemenu).

It's **local-only** — it reads `~/.claude/` and your configured project folders, and runs no network calls of its own.

## Support

If agentctl saves you clicks and tab-hunting, you can support its development — it's optional and always appreciated.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)

---

Repo: [github.com/roypadina/agentctl](https://github.com/roypadina/agentctl) · MIT © Roy Padina · [Support on Ko-fi ☕](https://ko-fi.com/roypadina)
