# Redpen

A [Herdr](https://herdr.dev) mod: comment on Claude Code's latest reply, block by block, and send all the comments back as one message. Keyboard-first.

![Redpen](preview.png)

Diff review tools comment on the code. Redpen is for what Claude *said*: the plan, the explanation, the options it listed. Press `Cmd+U`, move with `j` / `k`, press `Enter` to comment, and press `Cmd+Enter` to send.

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
- Makes no network requests. Remote images in a reply are shown as `[image: alt]` and are not loaded.

Requires `python3`, `jq` and `hc` on your `PATH`. Tested on macOS with Herdr 0.1.12 and Claude Code only.

## Keys

| Key | Action |
| --- | --- |
| `j` / `k` | Next / previous block |
| `g` / `G` | First / last block |
| `Ctrl+D` / `Ctrl+U` | Move through a long block |
| `Enter` | Comment on the selected block |
| `d` | Delete the selected block's comment |
| `a` | Go to the overall comment |
| `r` | Reload the latest reply |
| `n` | Switch to a new reply, discarding comments |
| `q` | Close and go back to Claude |
| `Cmd+Enter` | Save the comment, or send when in the list |
| `Esc` | Leave the comment box |

## Known limits

- Text left in Claude's input box is sent along with your comments, so clear it first.
- Redpen uses the focused Claude. There is no picker yet.
- `Ctrl+D` stops at an estimated height, so blank space can appear at the end.

See [RECIPE.md](RECIPE.md) for the full brief.

## License

MIT
