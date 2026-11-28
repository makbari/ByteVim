# Keymaps

- LSP keymaps go in `lua/utils/lsp_keymaps.lua`. They are buffer-local and are set on attach through `ByteVim.lsp.on_attach` in `lua/plugins/lspconfig.lua`.
- `fzf-lua` is the only picker. Write picker keymaps and plugin picker options for `fzf-lua`.
- When you add, change or remove a keymap, update the keymap list in `README.md`.
