# nvim

My Neovim config. Based on [ThePrimeagen's init.lua](https://github.com/ThePrimeagen/init.lua).

Plugin management is [lazy.nvim](https://github.com/folke/lazy.nvim), which
bootstraps itself on first launch. LSP servers and debug adapters are installed
by [mason](https://github.com/williamboman/mason.nvim), also automatically.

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
- A [Nerd Font](https://www.nerdfonts.com/) for icons

macOS:

```sh
brew install neovim ripgrep deno
```

Language toolchains are only needed for the languages you actually use — `go`
for `gopls`/`delve`, `rustup` for `rust-analyzer`, `node` for
`tailwindcss-language-server` and `prettier`.

Formatters used by [conform](https://github.com/stevearc/conform.nvim) are
expected on `$PATH`: `stylua` (lua), `gofmt` (go), `prettier` (js/ts),
`mix` (elixir).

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
```

Leader is `<space>`.

`lua/theprimeagen/lazy/local.lua` points at plugins checked out under
`~/personal`. It's commented out by default — that's the file to edit for
machine-specific paths.
