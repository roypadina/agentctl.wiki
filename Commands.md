# Commands

There's one command — **`agentctl`** — (no short alias). It opens the menu in **New** mode; `-r`/`--resume` opens it in **Resume** mode.

```bash
agentctl          # New-session menu (default)
agentctl -r       # Resume menu
agentctl --resume # same as -r
agentctl -p "the WAF deploy last week"   # Resume, already asking Claude which session you mean
agentctl new            # same as bare agentctl
agentctl resume         # same as -r (with an id: resume that session)
```

Inside the menu, `⇥` (Tab) switches between **New** and **Resume** at any time, so you can start in either and flip.

> Want per-tool shortcuts? Add your own shell aliases. The tool you launch is chosen in-menu (`⇧⇥` cycles it).

## Non-interactive subcommands

```bash
agentctl ls [--cwd <path>] [--active] [--json] [--sort updated|started|name] [--limit N]
            [--hidden | --deleted | --all] [--tool | --interactive]
agentctl peek <id> [--full] [--head N --tail N]   # print a transcript
agentctl recap <id> [--refresh]                   # AI summary of a session (cached)
agentctl resume <id> [--yes] [--cwd <override>] [--profile <email|name|path>]   # resume by id (prefix ≥ 4 chars)
agentctl profiles [--json]                        # list Claude accounts (for --profile)
agentctl path <id>                                # print the .jsonl path
agentctl config --setup | --edit | --path         # manage the shared config
agentctl name|note|label|flag|remind|due|done [-s <id>] …  # annotate a session (see `agentctl --help`)
agentctl hide|delete <id>… [--undo]               # tidy the list; transcripts are never touched
agentctl annotations [--due]                      # everything you annotated
agentctl --help                                   # full usage
```

`<id>` accepts a unique prefix (≥ 4 characters). `resume` launches `claude --resume <id> --permission-mode auto` (or `--dangerously-skip-permissions` with `permission_mode = "bypassPermissions"`) in the session's working directory.

An annotation can outlive its transcript. `annotations` marks it `(transcript gone)`; the annotation commands still take its id or prefix (`agentctl done <id>` silences its reminder), while `resume` / `path` say `transcript gone; annotation only`.

### `recap` — what was this session doing?

`agentctl recap <id>` prints a short AI summary of a session (what it was working on, key
decisions, current state, open follow-ups) so you can decide whether to resume it without reading the
whole transcript. It feeds a token-capped head+tail excerpt to `claude -p` with the cheap/fast **haiku**
model and **caches** the result to `~/.config/agentctl/recaps/<id>.md` — re-running (or pressing `r`
in the menu) is then instant. `--refresh` regenerates and overwrites the cache.

| Env | Default | What |
|---|---|---|
| `AGENTCTL_RECAP_MODEL` | `haiku` | Model passed to `claude -p --model …` |
| `AGENTCTL_CLAUDE_BIN` | `claude` | The agent binary recap shells out to |

### `-p` — ask Claude which session it was

`agentctl -p "<question>"` (or `S` in the Resume menu) lets you describe a session from memory —
*"the one where we deployed the WAF in the past few days"*. Claude reads a compact catalog of your
sessions (name, original title, working directory, ClaudWork folder, labels, note, first prompt, cached
recap — never the transcripts themselves), picks the matches and says why; they list like full-text
search hits (`↵` resume, `p` peek). Keep typing to narrow it down: follow-ups continue the same
conversation, and `⇥` flips between the ask box and the results. With stdout piped
(`agentctl -p … | cat`) it prints the matches instead, and exits 1 when nothing matched.

The finder runs `claude -p` isolated — no tools, plugins, MCP servers, hooks or saved transcript, from an
empty `~/.config/agentctl/find/` — so a question takes about 10 seconds on haiku and costs a fraction
of a cent. It needs the Claude Code CLI.

| Env | Default | What |
|---|---|---|
| `AGENTCTL_FIND_MODEL` | `haiku` | Model passed to `claude -p --model …` |
| `AGENTCTL_CLAUDE_BIN` | `claude` | The agent binary the finder shells out to |

## Keyboard — New

| Key | Action |
|---|---|
| `↑` / `↓` | Move selection |
| type | Fuzzy-filter the project dirs |
| `↵` | Launch the selected tool in the dir |
| `⇥` | Switch to **Resume** |
| `⇧⇥` | Cycle the tool (e.g. Claude ⇄ Codex) |
| `^n` | New directory (then launch) |
| `^t` | Open in tmux |
| `^p` | `git pull` first, then launch |
| `^f` | Reveal in Finder |
| `^`-key | Open a configured IDE, then launch |
| `?` | Full keymap overlay |
| `esc` | Clear the filter / quit |

## Keyboard — Resume

| Key | Action |
|---|---|
| `↑` / `↓` (or `j` / `k`) | Move selection |
| `↵` | Resume the selected session |
| `p` | **Peek** the transcript (scroll: `↑`/`↓`, `g`/`G`, `pgup`/`pgdn`) |
| `r` | **Recap** the highlighted session (`claude -p` · haiku, cached) |
| `/` | Fuzzy-filter the list |
| `s` | Full-text **search** across all transcripts |
| `S` | **Ask Claude** which session it was — then chat to narrow it down (`⇥` ask box ↔ results, `esc` cancel / back) |
| `o` / `O` | **Sort** by the next column (last used · name · status · branch · work · cwd) / reverse it — the header marks it ▼ (natural) or ▲ (reversed) |
| `^r` | Refresh sessions from disk |
| `⇥` | Switch to **New** |
| `?` | Help overlay |
| `q` | Quit |

Highlighting a row shows a **details pane** with its full metadata (id, status, branch, started, **last
used**, cwd) plus the recap — no need to open the session first.

The **WORK** column (terminals ≥ 100 columns) shows the `~/ClaudWork/<folder>` a session worked in — the folder its own tool calls name most — for ad-hoc work started outside a repo.

A **`⚠`** marks a session whose working directory couldn't be decoded with confidence — press `↵` twice to resume anyway, or use `agentctl resume <id> --cwd <path>`. See [Architecture → cwd decoding](Architecture#cwd-decoding).
