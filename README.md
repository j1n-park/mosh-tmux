# mosh-tmux

Shareable tmux configuration and a `mosh-tmux` zsh helper.

## Requirements

- `tmux` 3.2 or newer for the bundled status-line formatting.
- `mosh` and `zsh` for the `mosh-tmux` helper.
- `ssh`/`scp` when installing on a remote machine.

## Files

- `.tmux.conf`: tmux settings and status bar style.
- `mosh-tmux.zsh`: zsh function that connects with `mosh` and attaches or creates a tmux session.

## Install locally

```sh
./install.sh
```

The installer copies `.tmux.conf` and `mosh-tmux.zsh`, then adds this line to
`~/.zshrc` if needed:

```sh
[ -f "$HOME/.mosh-tmux.zsh" ] && source "$HOME/.mosh-tmux.zsh"
```

Reload zsh:

```sh
source ~/.zshrc
```

## Install on a remote machine

```sh
./install.sh user@host
```

The installer copies `.tmux.conf` and `mosh-tmux.zsh` over SSH, backs up any
existing remote files to `*.bak.YYYYMMDD-HHMMSS`, and configures remote
`~/.zshrc` to source the helper.

Use the default `main` session:

```sh
mosh-tmux user@host
```

Use a named session:

```sh
mosh-tmux -s work user@host
```

Session names must not contain `:` because tmux uses that character as a target
separator.

Pass extra tmux arguments after the host, for example to start in a directory:

```sh
mosh-tmux -s work user@host -c ~/src
```

Show the helper usage:

```sh
mosh-tmux --help
```

## Clipboard

Tmux copy mode sends selections to your **local** system clipboard via OSC 52.
This requires Mosh **1.4.0 or newer on both ends** and a local terminal that
allows OSC 52 clipboard writes.

The tmux configuration explicitly selects the clipboard in OSC 52 sequences,
as required by Mosh 1.4.

After reinstalling the config on the remote host, reload it inside tmux with
`tmux source-file ~/.tmux.conf`, then disconnect and reconnect with `mosh-tmux`.
Drag to select text in a pane and release to copy, or enter copy mode with
`Ctrl-b [` and use your usual copy-mode keys. Test by pasting into a local app.

Pi's `Ctrl+X` and `/copy` also work when Pi is started from a new zsh inside
tmux: the helper enables `PI_CLIPBOARD_OSC52` so Pi sends its copy over Mosh.
Restart existing shells and Pi processes after installing. Tmux allows all
pane applications to write to your local clipboard, so only run trusted
applications in the session.

To paste local text into the remote pane, use your terminal's normal paste
shortcut. This does not continuously mirror clipboards.
