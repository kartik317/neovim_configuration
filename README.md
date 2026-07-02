# Neovim Configuration

A personal Neovim setup using `lazy.nvim`, a curated plugin layer, LSP support, completion, Telescope search, and Treesitter.

## Overview

This configuration is bootstrapped from `nvim/init.lua` and loads:
- `lua/config/options.lua`
- `lua/config/keybinds.lua`
- `lua/config/lazy.lua`
- `lua/config/lsp-keymaps.lua`

The plugin list is organized under `lua/plugins/` and `lua/plugins/lsp/`.

## Prerequisites

- Neovim 0.9+ (or the latest stable release compatible with `lazy.nvim`)
- Git

## Installation

1. Clone this repository to your Neovim config directory:

   ```bash
   git clone https://github.com/kartik317/neovim_configuration.git ~/.config/nvim
   ```

2. Open Neovim. `lazy.nvim` is bootstrapped automatically if not installed.

3. Run `:Lazy sync` inside Neovim to install plugins.

## Configuration Highlights

### Editor Options

- `number` enabled
- `cursorline` enabled
- `shiftwidth = 4`

### Keybindings

- `<leader>cd` → open file explorer (`:Ex`)
- `<C-n>` → toggle Neo-tree file explorer
- `<leader>w` → cycle focus to next window
- `<C-h>` / `<C-l>` → move focus left / right

### Telescope

- `<leader>ff` → find files
- `<leader>fg` → live grep
- `<leader>fb` → list buffers
- `<leader>fh` → help tags

### LSP Keybindings

When an LSP attaches, these mappings are enabled:

- `gR` → Telescope LSP references
- `gD` → go to declaration
- `gd` → go to definition
- `gi` → Telescope LSP implementations
- `gt` → Telescope LSP type definitions
- `<leader>ca` → code actions
- `<leader>rn` → rename symbol
- `<leader>D` → file diagnostics
- `<leader>d` → line diagnostics
- `[d` / `]d` → previous / next diagnostic
- `K` → hover documentation
- `<leader>rs` → restart LSP

## Plugin Summary

### Plugin manager

- `folke/lazy.nvim`

### UI and appearance

- `folke/tokyonight.nvim` with transparency
- `nvim-lualine/lualine.nvim`
- `nvim-neo-tree/neo-tree.nvim`
- `brenoprata10/nvim-highlight-colors`

### Completion

- `hrsh7th/nvim-cmp`
- `saadparwaiz1/cmp_luasnip`
- `hrsh7th/cmp-buffer`
- `hrsh7th/cmp-path`
- `L3MON4D3/LuaSnip`
- `rafamadriz/friendly-snippets`
- `onsails/lspkind.nvim`
- `hrsh7th/cmp-nvim-lsp`

### Search and navigation

- `nvim-telescope/telescope.nvim`
- `nvim-telescope/telescope-fzf-native.nvim`

### Syntax and editing

- `nvim-treesitter/nvim-treesitter`
- `MeanderingProgrammer/render-markdown.nvim`

### LSP and tooling

- `williamboman/mason.nvim`
- `williamboman/mason-lspconfig.nvim`
- `neovim/nvim-lspconfig`
- `WhoIsSethDaniel/mason-tool-installer.nvim`
- `antosha417/nvim-lsp-file-operations`
- `folke/lazydev.nvim`

## LSP Servers Managed by Mason

The following servers are ensured installed:

- `ts_ls`
- `html`
- `cssls`
- `tailwindcss`
- `lua_ls`
- `graphql`
- `emmet_ls`
- `prismals`
- `pyright`

## External Tools Managed by Mason

The following formatters and linters are installed:

- `prettier`
- `stylua`
- `isort`
- `black`
- `pylint`
- `eslint_d`

## Notes

- Plugin configuration is split across `lua/plugins/` and `lua/plugins/lsp/`.
- LSP keybindings and diagnostics styling are configured in `lua/config/lsp-keymaps.lua`.
- `lazy.nvim` change detection notifications are disabled by default.