gpython is a Python notebook in the terminal, inspired by marimo: cells know which
variables they define and use, and runs follow that graph.

Install and first steps are in the [README](https://github.com/igaurab/gpython#readme).
Inside gpython, `f1` (or `?` in cell mode) shows every key.

| Page | What is in it |
|---|---|
| [Command line](Command-line) | Starting gpython: files, folders, `--no-vim`, `--theme`, `--groups`, the uv flags |
| [Running cells](Running-cells) | Lazy and reactive run modes, the `r …` run keys, [concurrent cells](Running-cells#concurrent-cells) (independent cells run at the same time), the one-definition rules |
| [Keys](Keys) | The three modes, keys that work everywhere, cell mode, ex commands |
| [Vim](Vim) | Normal, visual and insert mode in the editor, and what differs from older gpython |
| [Variables and the debugger](Variables-and-the-debugger) | The variables panel, `breakpoint()`, loop pictures, time travel, recording limits |
| [Markdown cells](Markdown-cells) | Making, editing and rendering markdown cells |
| [Files, windows and tabs](Files-windows-and-tabs) | File explorer, outline, splits, window manager, tabs, buffers |
| [Python environments](Python-environments) | Switching venvs, new uv envs, installing packages, missing modules |
| [Images](Images) | Matplotlib figures in the terminal, the full-screen viewer, `:img` |
| [Themes and status bar](Themes-and-status-bar) | Theme picker, the bottom bar's modules, cell headers, the config file |
| [Configuration](Configuration) | Every setting, its `:set` command and its `config.toml` key: concurrent cells, run mode, vim, autoinstall |
| [File formats](File-formats) | `.py` scripts, `# %%` cells, marimo notebooks, `.ipynb` |
| [Development](Development) | Source layout, tests, how a release is made |
