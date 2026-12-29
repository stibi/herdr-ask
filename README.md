# herdr-ask

Find the herdr pane where you worked on something by describing it.

A popup asks what you were working on, Claude searches the conversations open in
the current herdr session, and Enter takes you to the pane you pick.

## Setup

Needs `python3`, `fzf` and a logged-in `claude`.

```bash
herdr plugin link ~/dev/moje/herdr-ask
```

```toml
[[keys.command]]
key = "prefix+a"
type = "plugin_action"
command = "stibi.ask.open"
description = "find a conversation"
```

Then run `herdr server reload-config`.

From a shell, `python3 ask.py "vault backups to r2"` prints the matches as JSON.

## How it works

1. `herdr agent list` gives each agent's session id, which names its transcript in
   `~/.claude/projects`. The pane you open the popup from is left out.
2. The conversation text, without tool traffic, is written to one file per pane in
   the plugin state directory. Only changed transcripts are read again.
3. `claude -p` gets the list of conversations and searches those files. It has only
   Read, Grep and Glob, confined to that directory.

It covers Claude Code agents of the current herdr session only.

`HERDR_ASK_MODEL` or `--model` overrides the default model (`haiku`).
