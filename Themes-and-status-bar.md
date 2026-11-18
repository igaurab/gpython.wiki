## Themes

`ctrl+t` opens a theme picker with live preview: move through the list and
the whole notebook (editor syntax colours included) changes as you go;
`enter` keeps the theme and writes it to `~/.config/gpython/config.toml`,
`escape` restores the one you had. Every later session starts in the saved
theme. `:theme name` does the same without the picker and is saved too;
`--theme name` applies to that run only; `:theme` alone shows the current one.

The default theme, `terminal` (also `:theme default`), uses your terminal's
own colours and background, so gpython looks like whatever colorscheme the
terminal has. Syntax colours are the terminal's 16 named colours.

Themes: terminal, catppuccin (mocha, macchiato, frappe, latte), gruvbox (dark, light),
material (oceanic, palenight, darker, lighter), nord, dracula, tokyo-night,
solarized (dark, light), monokai, plus Textual's built-in themes.

## Bottom bar

The last row shows the mode badge on the left and, on the right, modules like a tmux
status line: the clock, the host name, cpu, ram and gpu (gpu only where `nvidia-smi`
exists). All are on by default. cpu and gpu draw the last twelve samples as vertical
bars, btop style (`cpu ▂▃▅▃▂ 33%`), ram is a block meter (`ram ▪▪▪▪▪▪ 55% 14.1G/32.0G`);
every bar and number is green under 30%, yellow under 80%, red above. In the config:

```toml
status_bar = true
[status]
cpu = false
layout = "mode clock host ram"
clock_format = "%H:%M"
style = "tmux"
```

`status.<module> = false` drops a module, `status.layout` orders them (`mode clock host
cpu ram gpu` is the default), `status.clock_format` is a `strftime` pattern, `status.style
= "tmux"` draws one level glyph in brackets (`cpu [▃] 51%`) instead of the btop graphs.
`:set nostatusbar` hides the whole bar and `:set statusbar` brings it back.

## Cell headers

Cell headers read `✓ c3 [4] 1.25s  defines x · uses y`: display position,
execution count (like Jupyter's `In [4]`) and, when `t` has turned it on, the run
time (`12ms`, `420ms`, `1.25s`, `1m 05s`).

## Config file

Settings are remembered in `~/.config/gpython/config.toml`: `vim`, `line_numbers`, `timing`, `run_mode`, `theme`, `status_bar`, the `[status]` table above, `install_mode` and the `debug_*` keys described in [Variables and the debugger](Variables-and-the-debugger).
