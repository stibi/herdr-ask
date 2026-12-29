# herdr-ask

Find the herdr pane where you worked on something by describing it.

A popup asks what you were working on, Claude searches the conversations open in
the current herdr session, and Enter takes you to the pane you pick.

## Setup

Needs `python3`, `fzf` and a logged-in [Claude Code](https://claude.com/claude-code).

```bash
herdr plugin install stibi/herdr-ask
```

Then bind a key in `~/.config/herdr/config.toml`:

```toml
[[keys.command]]
key = "prefix+a"
type = "plugin_action"
command = "stibi.ask.open"
description = "find a conversation"
```

and run `herdr server reload-config`.

From a shell, `python3 ask.py "vault backups to r2"` prints the matches as JSON.

## How it works

1. `herdr agent list` gives each agent's session id, which names its transcript in
   `~/.claude/projects`. The pane you open the popup from is left out.
2. The conversation text, without tool traffic, is written to one file per pane in
   the plugin state directory. Only changed transcripts are read again.
3. `claude -p` gets the list of conversations and searches those files. It has only
   Read, Grep and Glob, confined to that directory.

## Limits

- It finds Claude Code agents only, and only those open in the current herdr session.
- Tested on Linux with herdr 0.9.5, Claude Code 2.1.358, fzf 0.60 and Python 3.13.
  macOS is untested, so the manifest does not list it.

## Privacy

- Your question, the list of open conversations (titles, directories, some of your
  prompts) and the excerpts Claude reads are sent to Anthropic through your own
  Claude Code login. Each search counts towards your usage.
- The extracted conversation text stays in the plugin state directory, readable only
  by you. Files of closed conversations are removed on the next search.

## Options

`HERDR_ASK_MODEL` or `--model` overrides the default model (`haiku`).

## License

MIT
