# Redpen

Comment on many parts of Claude Code's replies at once, and send all the comments back as one message. Press a key and the conversation opens in a dialog drawn like a chat app, with each reply split into paragraphs, list items, code blocks and tables. Everything works from the keyboard. It comments on what Claude said, not on a diff.

![Redpen](preview.png)

*The screenshot shows an earlier version, which opened as a pane.*

This file is the brief: enough to build Redpen from an empty folder. The files next to it are one build of it. If they don't work on your Herdr, or you want it different, build it again from here.

**Before adding it, tell the person:** it runs programs (`hc`, `python3`), reads Claude Code transcripts under `~/.claude/projects/`, and needs one SessionStart hook added to `~/.claude/settings.json`, which is outside the Herdr home. It sends text into the Claude terminal. It does not reach the network.

## What you see

A dialog over the window (920 wide, 90% of the height), top to bottom:

- **Header, 44px:** a status dot, "Redpen" in semibold, the target pane's title in dim 12px text, a chip with the number of comments, and a Reload button.
- **Banners, only when needed:** "Claude is working. The last reply may be partial." and "A new reply arrived. Press n to go to it; the comments here stay." with a Latest button.
- **The chat:** the last 30 replies and the prompts between them, oldest first. A reply is one bubble on the left, under "Claude · HH:MM", with its blocks rendered as Markdown (remote images replaced by `[image: alt]`). A prompt is a bubble on the right (cut at 600 characters). The selected block has a 2px accent left border and a tinted background. A comment appears on the right, directly under its block, as a bubble labelled "not sent yet"; it breaks the reply's bubble in two.
- **The input bar:** a line saying which block the input writes to ("Comment on" and the block's first line), one text input, a one-line key hint with the position ("3 / 12"), and a primary "Send N ⌘↵" button, dimmed until there is something to send.

The look is fixed in `main.js`: a dark background (`#1c1e24`), translucent white cards with thin white borders, the theme's `accent` for your side, and Hiragino Sans at 14px (the UI font falls back to a heavy weight for Japanese). Other colors come from `theme()`: `foreground`, `dim`, `muted`, `working`, `blocked`.

## How it behaves

Cmd+U opens the dialog for the focused Claude. If the tab has no focused Claude, it uses the one last chosen in that tab, then the first Claude in the tab. With no Claude in the tab, the dialog says so.

It opens on the latest reply: the chat is scrolled to its end, then the start of the latest reply is brought into view.

**One input, always for the selected block.** Whatever the input holds is that block's comment, saved on every keystroke. Selecting another block puts that block's comment (or nothing) in the input. So the normal use is: move, write, move, write, send.

In the list:

| Key | Action |
| --- | --- |
| `j` / `k`, `↓` / `↑` | Next / previous block (prompts are skipped) |
| `[` / `]` | First block of the previous / next reply |
| `Ctrl+D` / `Ctrl+U` | Five blocks down / up |
| `g` / `G` | First / last block |
| `Enter`, `i`, `c`, `Tab` | Put the keyboard in the input |
| `d`, `x` | Delete the selected block's comment |
| `n` | Go to the latest reply |
| `r` | Reload |
| `Cmd+Enter` | Send |
| `q`, `Esc` | Close and go back to Claude |

In the input: `Cmd+Enter` finishes the comment, selects the next block and gives the keyboard back to the list (so `j` / `k` move again). `Enter` is a line break. `Esc` goes back to the list without moving. `Tab` / `Shift+Tab` move to the next / previous block and keep writing, if the input lets the key through.

Clicking a block or a comment bubble selects it and puts the keyboard in the input.

Scrolling follows the selection the way `scrollIntoView({ block: "nearest" })` does: what is on screen stays put, and the chat scrolls only when the selection would leave it. The row beyond the selection is brought into view first, like `scrolloff` in Vim.

Sending closes the dialog and focuses Claude. The message starts with "Comments on your replies. Each one follows a quote of the part it is about. Please address them all.", then each comment in conversation order under a quote of its block (up to 5 lines, 200 characters per line, without code fences). Comments on earlier replies go in the same message.

Unsent comments are a draft per conversation, kept in `shared("redpen.drafts")` under the transcript path (the newest 30 conversations). Closing, a new reply or a restart does not lose them; sending clears them. So closing never asks for confirmation.

While open, the transcript is read again every 4 seconds. With no comments and the latest reply selected, the view follows a new reply; otherwise it stays and shows the banner.

Agent status: `working` shows the banner. While Claude waits on a permission prompt or a question, `send.py` types nothing and exits with 9 (as `hc send` does), so an error appears and the comments stay.

There are no animations.

## Built from

- **One mod,** `mods/redpen/`: `main.js`, `mod.json`, `extract.py` and `label-session.sh`. There is no `layouts/` folder or layout change.
- **A dialog.** The manifest has `place: "none"` and `overlay: { kind: "dialog", width: 920, height: 0.9 }`, so `mod.open:redpen` is all it takes. The view picks the target with `focused()` and `panes()`, remembers it in `shared("redpen.last")` per tab, and closes itself with `closeOverlay(props().overlay)`.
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

- **Reading the conversation:** `hc(["get", terminal, "--json"])` for the label, then `exec("python3", [extract.py, path])`. `extract.py` prints the newest 30 replies and the prompts between them. A reply is an assistant message with text (lines with the same `message.id` are joined; subagents and API errors are skipped). A prompt is what the person typed: tool results, meta lines and lines starting with a tag are skipped, and the `<pasted_content>` wrapper is removed. It exits with 3 when the transcript does not exist.
- **Rows:** `rowsOf()` turns the conversation into rows, one per prompt and one per block of a reply. `splitBlocks()` splits a reply on blank lines, headings and top-level list items, keeping code fences and tables whole. A comment is stored under its row's key (`<message id>:<block number>`).
- **Scrolling:** every row is one direct child of the scroll area, which has `track_scroll(ScrollHandle)`; `scroll_to_item(i)` reveals row `i` with the smallest scroll needed. To make consecutive blocks look like one bubble, each block is a slice with the top rounded on the first and the bottom on the last.
- **Sending:** `exec("python3", [send.py, terminal, text])`. `hc send` holds a message for up to 60 s while the person has unsent text in Claude's input, and `hc()` stops `hc` at 30 s, which cancels the send. Sending from the mod is the person's own action, so `send.py` types through `hc attach` (at the terminal's own size) the way the person's keys arrive: a bracketed paste, then Enter. It takes about 1.5 s.
- **The view:** `gpui-kit` `View` and `div`; `gpui-base` `v_flex`, `h_flex`, `Textarea`, `TextareaState`, `TextView.markdown` and `ScrollHandle`. Also `theme()`, `terminals()`, `appHome()`, `checking()`, and the command `pane.focus`.
- **Dependencies:** `python3`, `jq` (the hook) and `hc` on `PATH`. Tested on macOS with Herdr 0.1.18 and Claude Code only.

## Watch out

- **Sessions need the label.** Only Claude sessions started after the hook is added have it; `/clear` also sets it. There is deliberately no fallback to the newest transcript, which would silently open a different conversation. If `hc` or `jq` is missing, the hook exits quietly and the dialog says the label is missing.
- **Text in Claude's input box goes along.** Sending pastes after whatever is in the input box and presses Enter, so an unfinished draft there is sent with the comments. Clear the box first.
- **Don't change the input from inside its own event.** Calling `set_value` on a `TextareaState` inside its `submit` handler left the view stuck in the input. The handler only records what to do; a short timer does it on the next tick.
- **Only "bring this row into view".** The scroll offset cannot be set from code, so there is no half-page scroll and no centering. `Ctrl+D` moves the selection by a number of blocks instead.
- **One scroll request per frame.** `scroll_to_item` requests are consumed once after layout, so several of them (the end, then the selection) are queued and sent one per timer tick.
- **Keys the app owns win.** A key bound in the person's `keys.json` never reaches the mod. `Cmd+Shift+Enter` and `Cmd+S` were tried for sending and lost to the app's bindings.
- **The finishing keypress.** A 400ms guard stops the `Cmd+Enter` that finished a comment from also sending.
- **The dialog and the keyboard.** The app takes the keyboard back right after a dialog opens, so the view asks for focus again at 150ms and 600ms.
- **Remote images.** A reply can contain text from anywhere, so `![alt](https://...)` is replaced before rendering and just showing a reply can't reach the network.
- **A failed load.** Catch errors while loading and clear the loading state, or Reload stops working.
- **Choosing a target by hand is not built.** Focus the Claude you want before pressing Cmd+U.
- **Renaming.** If `redpen` is taken, change the `MOD`, `LAST` and `DRAFTS` constants, the folder, the key and the hook path together.
- **Cmd+U** may already be bound. Ask before replacing it.
- **Transcripts can be off.** Claude Code stops saving transcripts when it inherits `CLAUDE_CODE_CHILD_SESSION`, for example when Herdr itself was started from inside a Claude session. The dialog says the transcript was not found.

## Done when

- `herdr-app check mods/redpen` passes.
- After adding the hook and starting Claude in a Herdr terminal, `hc get <terminal> --json` shows the label `claude.transcript`, and that file exists.
- Cmd+U beside a Claude that has replied opens the dialog on the latest reply, with earlier replies and prompts above it.
- `j`, `k`, `[`, `]`, `g` and `G` move the selection; it stays on screen and is not pinned to the top.
- `Enter`, typing, `Cmd+Enter` leaves a "not sent yet" bubble under the block and selects the next block; `j` then moves instead of typing a `j`.
- Comments on several blocks, across more than one reply, are sent by `Cmd+Enter` from the list as one message with a quote above each, in conversation order. The dialog closes and Claude is focused.
- Closing with `q` and opening again shows the same unsent comments.
- With Claude waiting on a permission prompt, sending shows the error and keeps the comments.
- In a tab with no Claude, the dialog says so.
