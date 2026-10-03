# FAQ & Troubleshooting

## How is this different from tmux / `claude --resume`?

`claude --resume` resumes by id from memory — you still have to *know* which session and which folder. Agentctl **finds** the right one: fuzzy-search every past session by name/path/**transcript text**, preview the conversation, then resume it in its original cwd. The New side adds a frecency-sorted, fuzzy launcher across all your projects. tmux organizes *windows*; this organizes *agent sessions*.

## <a id="is-it-safe"></a>Is it safe? Does it phone home?

- **Open source (MIT)** — read or build every line.
- **Local-only.** It reads `~/.claude/` and your configured project folders and launches your terminal. **No network calls of its own, no analytics, no accounts.**
- **`--dangerously-skip-permissions`** is in the default Claude command (a launcher for your own machine). Change `runs` in your [config](Configuration) to drop it.

## macOS says it "can't verify the developer."

The app is **ad-hoc signed, not notarized** (notarization needs a paid Apple Developer ID — on the roadmap). Right-click *Agentctl* in `/Applications` → **Open**, or run once:

```bash
xattr -dr com.apple.quarantine "/Applications/Agentctl.app"
```

Prefer not to trust a prebuilt binary? [Build from source](Installation#from-source).

## A session shows a `⚠` — what does it mean?

The working directory couldn't be decoded with certainty (a `-` in a folder name is ambiguous — see [Architecture → cwd decoding](Architecture#cwd-decoding)). Resuming into the wrong directory is bad, so it asks first: press **`↵` twice** to resume anyway, or run `agentctl resume <id> --cwd /the/right/path`.

## Where did `cdx` go? How do I launch Codex?

There's no standalone `cdx` command anymore — Codex is a **tool inside** the menu. Run `agentctl` and press **`⇧⇥`** to cycle the tool to Codex, then `↵`. Want a dedicated command? Add your own alias, e.g. `alias cdx='agentctl'`.

## Why did my old commands disappear?

v0.2.0 replaced the three separate commands with a single **`agentctl`**. `brew upgrade --cask agentctl` removes the old links. See the [CHANGELOG](https://github.com/roypadina/agentctl/blob/main/CHANGELOG.md).

## Does it work on Linux / Windows?

The TUI is Node/ink so it's portable in principle, but cwd-decoding, `kill -0`/`ps` status, and the `~/.claude` layout are tuned for macOS, and the GUI is macOS-only. Linux/Windows aren't supported yet — interest welcome via an [issue](https://github.com/roypadina/agentctl/issues).

## The GUI can't find `agentctl`.

It probes `/Applications/Agentctl.app/Contents/Resources/cli/bin`, `/opt/homebrew/bin`, `/usr/local/bin`, and `~/.local/bin` for `agentctl`. Install via Homebrew, or `npm link` from source. For a custom location, set `$AGENTCTL_BIN`.
