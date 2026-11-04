# Redpen

Comment on Claude Code's latest reply, block by block, and send all the comments back as one message. Press a key and the reply opens in a pane beside Claude, split into paragraphs, list items, code blocks and tables. Everything works from the keyboard. It comments on what Claude said, not on a diff.

![Redpen](preview.png)

This file is the brief: enough to build Redpen from an empty folder. The files next to it are one build of it. If they don't work on your Herdr, or you want it different, build it again from here.

**Before adding it, tell the person:** it runs programs (`hc`, `python3`), reads Claude Code transcripts under `~/.claude/projects/`, and needs one SessionStart hook added to `~/.claude/settings.json`, which is outside the Herdr home. It sends text into the Claude terminal. It does not reach the network.

## What you see

A pane to the right of the Claude pane, top to bottom:

- **Header, 38px:** "Redpen" in semibold, the target's title and terminal address in dim 12px text, and a Reload button.
- **Banners, only when needed:** "Claude is working. This may be a partial reply." and "A new reply is available. Press n to switch; your comments will be discarded." with a Switch button.
- **The reply:** a scrolling column of blocks rendered as Markdown, with remote images replaced by `[image: alt]`. The selected block has a 2px accent left border and the theme's selected background. A saved comment appears as a raised card under its block. The comment box opens under the block, with "⌘↵ save / Esc cancel" and Save and Delete buttons.
- **Footer:** an "Overall comment (optional)" box of 2 rows, a one-line key hint in dim 11px text, the position and count ("3 / 12 · 1 comment"), and a primary "Send to Claude ⌘↵" button, dimmed until there is something to send.

Colors come from `theme()`: `accent`, `selected`, `raised`, `border`, `dim`, `muted`, `working`, `blocked`, `solid`.

## How it behaves

Cmd+U opens the pane for the focused Claude. If the tab has no focused Claude, it uses the one last chosen in that tab, then the first Claude in the tab. With no Claude in the tab, a warning notification appears. If the pane is already open, Cmd+U focuses it and reloads.

In the list:

| Key | Action |
| --- | --- |
| `j` / `k`, `↓` / `↑` | Next / previous block |
| `g` / `G` | First / last block |
| `Ctrl+D` / `Ctrl+U` | Move through a long block; `Ctrl+U` at the top of the view shows the block above |
| `Enter`, `i`, `c` | Comment on the selected block |
| `d`, `x` | Delete the selected block's comment |
| `a` | Go to the overall comment |
| `r` | Reload the latest reply |
| `n` | Switch to the new reply, discarding comments |
| `q` | Close and go back to Claude. With unsent comments, the first `q` warns and the second closes |
| `Cmd+Enter` | Send to Claude |

In the comment box, `Cmd+Enter` saves and `Esc` cancels. An empty comment removes the existing one. In the overall box, `Cmd+Enter` sends and `Esc` goes back to the list.

Clicking a block or a comment card opens the comment box. The wheel scrolls, and wheeling up at the top of the view shows earlier blocks.

Sending closes the pane and focuses Claude. The message starts with "Comments on your previous reply. Please address them.", then each comment in block order under a quote of its block (up to 5 lines, 200 characters per line, without code fences), then "Overall comment:" and its text.

Agent status: `working` shows the banner. While Claude waits on a permission prompt or a question, `hc send` refuses to type without `--force` (the mod treats exit code 9 as this case), so an error appears and the comments stay. `done` and `idle` look the same as each other. A reply that arrives while comments exist never replaces them on its own: it shows the new-reply banner.

There are no animations.

## Built from

- **One mod,** `mods/redpen/`: `main.js`, `mod.json`, `extract.py` and `label-session.sh`. There is no `layouts/` folder or layout change.
- **Opening in two steps.** The manifest has `place: "none"` and a 1px `frame: "none"` popup, so `mod.open:redpen` runs the mod invisibly. That copy picks the target with `focused()` and `panes()`, remembers it in `shared("redpen.last")` per tab, closes itself with `closeOverlay` and opens the real view with `run("pane.split", { direction: "right", pane, mod: "redpen", props: { terminal, tab } })`. A mod pane needs no layout block, so one line in `keys.json` is all it takes.
- **A `keys.json` snippet,** merged into the person's keys:

  ```json
  { "global": { "cmd-u": "mod.open:redpen" } }
  ```

- **A Claude Code hook, outside Herdr.** `label-session.sh` stores the transcript path in the terminal label `claude.transcript` with `hc label`. Merge this into `~/.claude/settings.json` without touching existing hooks, and adjust the path if the Herdr home is elsewhere:

  ```json
  {
    "hooks": {
      "SessionStart": [
        { "hooks": [{ "type": "command", "command": "sh ~/.config/herdr-app/mods/redpen/label-session.sh", "timeout": 10 }] }
      ]
    }
  }
  ```

- **Reading the reply:** `hc(["get", terminal, "--json"])` for the label, then `exec("python3", [extract.py, path])`. `extract.py` prints the last assistant message that has text, joining lines with the same `message.id` and skipping subagents and API errors. It exits with 3 when the transcript does not exist.
- **Blocks:** `splitBlocks()` splits on blank lines, headings and top-level list items, keeping code fences and tables whole.
- **Sending:** `hc(["send", terminal, text])`.
- **The view:** `gpui-kit` `View` and `div`; `gpui-base` `v_flex`, `h_flex`, `Textarea`, `TextareaState` and `TextView.markdown`. Also `theme()`, `terminals()`, `notify()`, `appHome()`, `nextCommand()`, and the commands `pane.focus`, `pane.close` and `redpen.reload`.
- **Dependencies:** `python3`, `jq` (the hook) and `hc` on `PATH`. Tested on macOS with Herdr 0.1.12 and Claude Code only.

## Watch out

- **Sessions need the label.** Only Claude sessions started after the hook is added have it; `/clear` also sets it. There is deliberately no fallback to the newest transcript, which would silently open a different conversation. If `hc` or `jq` is missing, the hook exits quietly and the pane says the label is missing.
- **Text in Claude's input box goes along.** `hc send` pastes and presses Enter, so an unfinished draft in the input box is sent with the comments. Clear the box first. The mod cannot read the box, and clearing it would throw the draft away.
- **No scrolling API.** A plain `div` cannot be scrolled from code. `list()` ignores `track_scroll` (the log says so) and cannot hold text inputs or handlers in its rows. So the view draws `blocks.slice(top)` with `top` one block above the selection, and changes the scroll area's id to reset it. `Ctrl+D` shifts the content with a negative margin.
- **Remote images.** A reply can contain text from anywhere, so `![alt](https://...)` is replaced before rendering and just showing a reply can't reach the network. On Herdr 0.1.12 the renderer draws such an image blank without requesting it (a local server received nothing, with or without the replacement), so the replacement is a safeguard against a later version and keeps the alt text readable.
- **A failed load.** Catch errors while loading the reply and clear the loading state, or Reload stops working.
- **Heights are estimates.** Elements cannot be measured, so `Ctrl+D` stops at a height worked out from line counts. Blank space can appear at the end.
- **Taking the keyboard back.** So that keys work right after moving back to the pane, a 150ms timer calls `focus()` at the moment the pane becomes focused. Only at that moment: doing it constantly would steal input from pickers opened above it.
- **The saving keypress.** The `Cmd+Enter` that saves a comment also reaches the root handler. A 300ms guard stops it from sending too.
- **Choosing a target by hand is not built.** Focus the Claude you want before pressing Cmd+U.
- **Renaming.** If `redpen` is taken, change the `MOD` and `LAST` constants, the folder, the key and the hook path together.
- **Cmd+U** may already be bound. Ask before replacing it. Don't pick a plain ctrl+letter that programs rely on.
- **Transcripts can be off.** Claude Code stops saving transcripts when it inherits `CLAUDE_CODE_CHILD_SESSION`, for example when Herdr itself was started from inside a Claude session. The pane says the transcript was not found.

## Done when

- `herdr-app check mods/redpen` passes.
- After adding the hook and starting Claude in a Herdr terminal, `hc get <terminal> --json` shows the label `claude.transcript`, and that file exists.
- Cmd+U beside a Claude that has replied opens a pane on the right with that reply split into blocks; a second Cmd+U focuses it and adds no pane.
- `j`, `k`, `g` and `G` move the selection and it stays on screen, including in a reply longer than the pane.
- `Enter`, typing, `Cmd+Enter` saves a comment and shows its card. `Esc` in the box keeps the old text. Typing `j` in a box types a `j`.
- `Cmd+Enter` in the list sends one message with the quotes and comments in block order, closes the pane and focuses Claude.
- With Claude waiting on a permission prompt, sending shows the error and keeps the comments.
- `q` with no comments closes at once; with comments it needs a second press.
- In a tab with no Claude, Cmd+U shows the warning and opens nothing.
