# ByteVim

ByteVim is a personal Neovim config in Lua, managed by lazy.nvim. Its layout comes from LazyVim, but it does not depend on LazyVim.

Use the terms in [CONTEXT.md](CONTEXT.md) (plugin spec, plugin group, filetype pack, init chain).

## Checks

There is no test suite. Before you say a change is done, run these checks:

1. `stylua --check <changed files>` must pass. Many existing files are not formatted yet, so run stylua only on the files you changed.
2. `nvim --headless "+lua print(#require('lazy').plugins())" +qa` must print a number and no errors.

## Read when the task needs it

- Startup order, `_G.ByteVim` or `lua/utils/`: [docs/agents/bootstrap.md](docs/agents/bootstrap.md)
- Plugin specs, plugin groups or filetype packs: [docs/agents/plugins.md](docs/agents/plugins.md)
- LSP servers or LSP setup: [docs/agents/lsp.md](docs/agents/lsp.md)
- Keymaps of any kind: [docs/agents/keymaps.md](docs/agents/keymaps.md)
- Domain docs and ADRs: [docs/agents/domain.md](docs/agents/domain.md)
- Issues, PRDs and triage in `.scratch/`: [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md)
