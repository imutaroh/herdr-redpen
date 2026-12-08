# Redpen

A [Herdr](https://herdr.dev) mod: comment on many parts of Claude Code's replies at once, and send all the comments back as one message. Keyboard-first.

![Redpen](preview.png)

*The screenshot shows an earlier version, which opened as a pane. Redpen now opens as a dialog drawn like a chat app.*

Diff review tools comment on the code. Redpen is for what Claude *said*: the plan, the explanation, the options it listed. Press `Cmd+U` and the conversation opens as a chat: Claude's replies on the left, your prompts on the right. Move with `j` / `k`, press `Enter`, type, press `Cmd+Enter`, and go on to the next part. Each comment stays under its part as a "not sent yet" bubble. `Cmd+Enter` from the list sends them all, each under a quote of the part it is about.

## Install

Tell your agent:

```text
Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/imutaroh/herdr-redpen
```

Then restart Claude, or run `/clear`, so that the session gets its transcript label.

## What it touches

- Adds a `SessionStart` hook to `~/.claude/settings.json`. The hook labels the Herdr terminal with the transcript path.
- Adds `cmd-u` to your Herdr `keys.json`.
- Reads Claude Code transcripts under `~/.claude/projects/`.
- Runs `hc` and `python3`, and pastes your comments into the Claude terminal.
- Keeps unsent comments in Herdr's shared state (`redpen.drafts`), per conversation.
- Makes no network requests. Remote images in a reply are shown as `[image: alt]` and are not loaded.

Requires `python3`, `jq` and `hc` on your `PATH`. Tested on macOS with Herdr 0.1.18 and Claude Code only.

## Keys

In the list:

| Key | Action |
| --- | --- |
| `j` / `k` | Next / previous part |
| `[` / `]` | Previous / next reply |
| `Ctrl+D` / `Ctrl+U` | Five parts down / up |
| `g` / `G` | First / last part |
| `Enter`, `i` | Write a comment on the selected part |
| `d` | Delete the selected part's comment |
| `n` | Go to the latest reply |
| `r` | Reload |
| `Cmd+Enter` | Send all comments |
| `q`, `Esc` | Close. Unsent comments are kept |

While writing:

| Key | Action |
| --- | --- |
| `Cmd+Enter` | Done: back to the list, with the next part selected |
| `Enter` | Line break |
| `Esc` | Back to the list. What you typed is kept |

## Known limits

- Text left in Claude's input box is sent along with your comments, so clear it first.
- Redpen uses the focused Claude. There is no picker yet.
- The last 30 replies are shown.
- The colors and the font (Hiragino Sans) are fixed in `main.js`; they do not follow the theme except for the accent.

See [RECIPE.md](RECIPE.md) for the full brief.

## License

MIT
