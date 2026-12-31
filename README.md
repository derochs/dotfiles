# dotfiles

My tmux and Ghostty configuration.

## Install

```sh
git clone https://github.com/derochs/dotfiles.git ~/dotfiles
ln -sf ~/dotfiles/.tmux.conf ~/.tmux.conf
tmux source-file ~/.tmux.conf   # or Ctrl+a R inside tmux

# Ghostty (macOS), reload with Cmd+Shift+comma
mkdir -p ~/Library/Application\ Support/com.mitchellh.ghostty
ln -sf ~/dotfiles/ghostty/config.ghostty ~/Library/Application\ Support/com.mitchellh.ghostty/config.ghostty
```

## tmux keys

Prefix is `Ctrl+a`.

| Keys | Action |
| --- | --- |
| `Ctrl+a h/j/k/l` | Move between panes |
| `Ctrl+a Ctrl+h/j/k/l` | Resize the current pane (repeatable) |
| `Ctrl+a \|` / `Ctrl+a -` | Split side by side / top and bottom, in the current folder |
| `Ctrl+a c` | New window in the current folder |
| `Ctrl+a z` | Zoom the current pane |
| `Ctrl+a s` | Session and window switcher with previews |
| `Ctrl+a F` | Jump to a session by name |
| `Ctrl+a g` | Floating scratch terminal |
| `Ctrl+a T` | Toggle pane titles |
| `Ctrl+a R` | Reload the config |

Mouse mode is on; selecting text copies it to the macOS clipboard.
