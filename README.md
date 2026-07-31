# nvim

My Neovim config. Based on [ThePrimeagen's init.lua](https://github.com/ThePrimeagen/init.lua).

Plugin management is [lazy.nvim](https://github.com/folke/lazy.nvim), which
bootstraps itself on first launch. LSP servers and debug adapters are installed
by [mason](https://github.com/williamboman/mason.nvim), also automatically.

Leader is `<space>`.

## Install

```sh
git clone https://github.com/FelixMDM/nvim ~/.config/nvim
nvim
```

First launch clones every plugin and installs the LSP servers. Let it finish,
then quit and reopen.

To try it without clobbering an existing config:

```sh
git clone https://github.com/FelixMDM/nvim ~/.config/felix-nvim
NVIM_APPNAME=felix-nvim nvim
```

## Requirements

- Neovim >= 0.10 (developed on 0.11.3)
- `git`, `make`, and a C compiler — treesitter parsers and `luasnip`'s
  `jsregexp` are compiled locally
- [ripgrep](https://github.com/BurntSushi/ripgrep) — telescope grep
- [deno](https://deno.com) — build step for `peek.nvim` (markdown preview).
  Skip it and only that plugin fails.
- A [Nerd Font](https://www.nerdfonts.com/) — the terminal profile below uses
  Droid Sans Mono Nerd Font

macOS:

```sh
brew install neovim ripgrep deno
brew install --cask font-droid-sans-mono-nerd-font
```

Language toolchains are only needed for the languages you actually use — `go`
for `gopls`/`delve`, `rustup` for `rust-analyzer`, `node` for
`tailwindcss-language-server` and `prettier`.

Formatters used by conform must be on `$PATH`: `stylua` (lua), `gofmt` (go),
`prettier` (js/ts), `mix` (elixir).

Two keymaps (`<C-f>`, `<M-h>`) shell out to a `tmux-sessionizer` script that
lives outside this repo. They no-op harmlessly if it isn't installed.

## Colors

Four colorschemes ship as plugins and are version-pinned like everything else:
[rose-pine](https://github.com/rose-pine/neovim),
[tokyonight](https://github.com/folke/tokyonight.nvim),
[gruvbox](https://github.com/ellisonleao/gruvbox.nvim), and
[brightburn](https://github.com/erikbackman/brightburn.vim).

Default is `rose-pine-moon`. An autocmd in `lua/theprimeagen/init.lua` swaps to
`tokyonight-night` for Zig buffers and back for everything else.

`ColorMyPencils(color)` is a global defined in `lua/theprimeagen/lazy/colors.lua`.
It applies a colorscheme and then blanks `Normal`/`NormalFloat` backgrounds, so
**Neovim renders transparent and inherits the terminal's background**. Call it
from anywhere: `:lua ColorMyPencils("gruvbox")`.

Because of that transparency, the colorscheme alone doesn't reproduce the look —
the terminal profile does half the work. Mine is exported to
`terminal/iterm2-profile.json` (iTerm2 → Settings → Profiles → Other Actions →
Import JSON Profiles). It's black background at 27% transparency with blur, grey
foreground, Droid Sans Mono Nerd Font 16.

I run no `tmux.conf`, so tmux uses defaults. If truecolor looks washed out
inside tmux on a new machine, that's the cause — add:

```tmux
set -g default-terminal "tmux-256color"
set -ga terminal-overrides ",*256col*:Tc"
```

## Tools

**Navigation & search** — [telescope](https://github.com/nvim-telescope/telescope.nvim)
(fuzzy finder, pinned to `0.1.5`), plus netrw as the file explorer (banner off,
25% split).

**LSP & completion** — `nvim-lspconfig` + `mason` auto-install `lua_ls`,
`rust_analyzer`, `gopls`, `tailwindcss`; `zls` is configured if present.
Completion is [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) with LSP, buffer,
path and snippet sources. [fidget](https://github.com/j-hui/fidget.nvim) shows
LSP progress. Diagnostics use rounded-border floats.

**Formatting** — [conform](https://github.com/stevearc/conform.nvim), manual
only (no format-on-save). There *is* a format-adjacent autocmd: trailing
whitespace is stripped from every buffer on write.

**Syntax** — [treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
with `auto_install`, plus a custom `templ` parser. Highlighting is disabled for
HTML and for files over 100KB. `treesitter-context` pins the enclosing scope to
the top of the window.

**Git** — [fugitive](https://github.com/tpope/vim-fugitive).

**Testing & debug** — [neotest](https://github.com/nvim-neotest/neotest) with
the Go adapter (testify-aware), and [nvim-dap](https://github.com/mfussenegger/nvim-dap)
+ dap-ui, with `delve` installed via mason. Test output can be routed into a DAP
session.

**Editing** — [LuaSnip](https://github.com/L3MON4D3/LuaSnip) with
friendly-snippets, [undotree](https://github.com/mbbill/undotree),
[trouble](https://github.com/folke/trouble.nvim) for the diagnostics list,
[zen-mode](https://github.com/folke/zen-mode.nvim).

**Safety** — [cloak](https://github.com/laytan/cloak.nvim) masks values after
`=` in `.env*`, `wrangler.toml`, and `.dev.vars` so secrets don't end up in
screenshares.

**Misc** — [peek.nvim](https://github.com/toppair/peek.nvim) (`:PeekOpen` /
`:PeekClose` for live markdown preview), [vim-be-good](https://github.com/ThePrimeagen/vim-be-good)
(`:VimBeGood`), [golf](https://github.com/vuciv/golf), `php.nvim`, `jai.vim`,
and cellular-automaton for when the code is beyond saving.

Undo history is persisted to `~/.vim/undodir` (created on startup if missing),
and swap/backup files are off.

## Wrapping and resizing

Wrap is **off** — long lines scroll off-screen rather than wrapping.

`linebreak`, `breakindent`, `breakindentopt=shift:2` and `showbreak` are still
set in `set.lua` but do nothing while wrap is off. Flip `vim.opt.wrap = true`
and they take over: breaks land on word boundaries, wrapped segments stay
aligned under the original indent with a small hang, and `↳` marks them. If you
do turn wrap on, consider mapping bare `j`/`k` to `gj`/`gk` so the cursor steps
through a wrapped line instead of jumping the whole thing.

A `VimResized` autocmd runs `tabdo wincmd =` so splits re-balance when the tmux
pane or terminal changes size. Neovim resizes itself on `SIGWINCH` regardless,
but it preserves the old split proportions, which is what reads as the editor
lagging behind the window.

If Neovim still doesn't fill a resized tmux window, check `window-size` before
reaching for `aggressive-resize`:

```sh
tmux show-options -g window-size
```

On tmux >= 2.9 this defaults to `latest`, meaning the window is sized to
whichever client had the most recent activity — which is generally the right
behaviour and needs no configuration. `aggressive-resize` only has any effect
when `window-size` is `smallest` or `largest`; under `latest` it is a no-op.

The stale-size problem it exists to solve only appears under `smallest`, where
a window is clamped by every client attached to the session, including one
that is sitting on a different window. If you deliberately switch to that mode,
then `setw -g aggressive-resize on` narrows the clamp to clients actually
viewing the window.

## Keybinds

Leader is `<space>`. `<leader>` below means space.

### Files & search

| Key | Action |
| --- | --- |
| `<leader>pv` | Open netrw (back to file explorer) |
| `<leader>pf` | Find files |
| `<C-p>` | Find git files |
| `<leader>ps` | Grep — prompts for a string |
| `<leader>pws` | Grep the word under cursor |
| `<leader>pWs` | Grep the WORD under cursor |
| `<leader>vh` | Help tags |

### Motion & editing

| Key | Action |
| --- | --- |
| `J` (visual) | Move selection down |
| `K` (visual) | Move selection up |
| `J` (normal) | Join line, keeping cursor in place |
| `<C-d>` / `<C-u>` | Half-page down/up, cursor centered |
| `n` / `N` | Next/prev search result, centered |
| `=ap` | Reformat paragraph, keeping position |
| `<leader>p` (visual) | Paste over selection *without* clobbering the register |
| `<leader>y` / `<leader>Y` | Yank to system clipboard |
| `<leader>d` | Delete to the void register |
| `<leader>s` | Replace the word under cursor across the file |
| `<leader>x` | `chmod +x` the current file |
| `<C-c>` (insert) | Escape |
| `Q` | Disabled |
| `<leader><leader>` | `:source` the current file |

### Quickfix & location list

| Key | Action |
| --- | --- |
| `<C-k>` / `<C-j>` | Next/prev quickfix item, centered |
| `<leader>k` / `<leader>j` | Next/prev location list item, centered |

### LSP

Bound on attach, so they only exist in buffers with a live server.

| Key | Action |
| --- | --- |
| `gd` | Go to definition |
| `K` | Hover docs |
| `<leader>vws` | Workspace symbol |
| `<leader>vd` | Open diagnostic float |
| `<leader>vca` | Code action |
| `<leader>vrr` | References |
| `<leader>vrn` | Rename |
| `<C-h>` (insert) | Signature help |
| `[d` / `]d` | Next/prev diagnostic |
| `<leader>zig` | Restart the LSP |
| `<leader>f` | Format buffer (conform) |

### Completion (insert mode)

| Key | Action |
| --- | --- |
| `<C-n>` / `<C-p>` | Next/prev completion item |
| `<C-y>` | Confirm selection |
| `<C-Space>` | Trigger completion |

### Snippets

| Key | Action |
| --- | --- |
| `<C-s>e` | Expand snippet |
| `<C-s>;` | Jump to next placeholder |
| `<C-s>,` | Jump to previous placeholder |
| `<C-E>` | Cycle the active choice node |

### Git (fugitive)

| Key | Action |
| --- | --- |
| `<leader>gs` | Git status |
| `gu` / `gh` | During a merge: take the left / right side |

Inside a fugitive buffer only:

| Key | Action |
| --- | --- |
| `<leader>p` | Push |
| `<leader>P` | Pull with rebase |
| `<leader>t` | Prefills `:Git push -u origin ` for you to complete |

### Testing (neotest)

| Key | Action |
| --- | --- |
| `<leader>tr` | Run nearest test |
| `<leader>ts` | Run the suite |
| `<leader>ta` | Run everything under cwd |
| `<leader>td` | Debug nearest test (via DAP) |
| `<leader>tv` | Toggle the summary panel |
| `<leader>to` | Open test output |
| `<leader>tf` | Run the current file as a Plenary test |

### Debugging (nvim-dap)

| Key | Action |
| --- | --- |
| `<F8>` | Continue / start |
| `<F10>` | Step over |
| `<F11>` | Step into |
| `<F12>` | Step out |
| `<leader>b` | Toggle breakpoint |
| `<leader>B` | Conditional breakpoint (prompts) |
| `<leader>dr` | Toggle REPL |
| `<leader>ds` | Toggle stacks |
| `<leader>dw` | Toggle watches |
| `<leader>db` | Toggle breakpoints list |
| `<leader>dS` | Toggle scopes |
| `<leader>dc` | Toggle console |

### Diagnostics (trouble)

| Key | Action |
| --- | --- |
| `<leader>tt` | Toggle the trouble list |
| `[t` / `]t` | Next / previous item |

### Go error-handling snippets

Normal mode, insert an error block below the cursor.

| Key | Expands to |
| --- | --- |
| `<leader>ee` | `if err != nil { return err }` |
| `<leader>ef` | `if err != nil { log.Fatalf(...) }` |
| `<leader>el` | `if err != nil { .logger.Error(...) }` |
| `<leader>ea` | `assert.NoError(err, "")` |

### UI & misc

| Key | Action |
| --- | --- |
| `<leader>u` | Toggle undotree |
| `<leader>zz` | Zen mode, 90 cols, numbers on |
| `<leader>zZ` | Zen mode, 80 cols, fully bare |
| `<leader>ca` | Make it rain |
| `<C-f>` | New tmux window running `tmux-sessionizer` |
| `<M-h>` / `<M-H>` | `tmux-sessionizer` in a vsplit / new window |

### Notes on quirks

`[d`/`]d` and `[t`/`]t` are inverted relative to the usual vim convention —
here the opening bracket goes *forward* and the closing bracket goes *back*.
Listed above as they actually behave.

The diagnostic pair is bound globally in `remap.lua`, deliberately. Neovim 0.11
ships its own `]d`/`[d`, so binding these on `LspAttach` (buffer-locally) meant
they only won in buffers with a language server attached — anywhere else the
built-in took over and the direction silently flipped. Binding globally keeps
one direction everywhere. Same reasoning applies if you ever add `]q`/`[q` or
other pairs Neovim now defines by default.


`<leader>t` is a prefix for tests (`tr`, `tv`, `ts`, `td`, `to`, `ta`, `tt`,
`tf`) but is *also* bound on its own to `:Git push -u origin ` inside fugitive
buffers. That's intentional and scoped to fugitive, but it means test binds are
shadowed there. Likewise `<leader>p` is paste-without-yank in visual mode, a
telescope prefix in normal mode, and push inside fugitive.

## Keeping machines in sync

`lazy-lock.json` pins every plugin to an exact commit and is committed. On the
second machine, `:Lazy restore` installs exactly those versions.

After updating plugins with `:Lazy sync`, commit the resulting lockfile change
so the other machine can pick it up.

## Layout

```
init.lua                      entry point, requires lua/theprimeagen
lua/theprimeagen/
  init.lua                    autocmds, LSP keymaps, colorscheme switching
  set.lua                     vim options
  remap.lua                   global keymaps
  lazy_init.lua               lazy.nvim bootstrap
  lazy/                       one file per plugin spec
    local.lua                 local/in-development plugins (machine-specific)
terminal/
  iterm2-profile.json         iTerm2 profile: colors, font, transparency
```

`lua/theprimeagen/lazy/local.lua` points at plugins checked out under
`~/personal`. It's commented out by default — that's the file to edit for
machine-specific paths.
