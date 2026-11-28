# LSP

- Servers are registered in `opts.servers` of the `nvim-lspconfig` spec in `lua/plugins/lspconfig.lua`. Filetype packs add to this table.
- `denols` and `vtsls` are both installed. `ByteVim.lsp.disable` uses the root pattern to choose one of them for each project (ADR-0004). When you change TypeScript or Deno setup, keep this rule so that the two servers never attach to the same buffer.
- Use `ByteVim.lsp.on_supports_method` to enable a feature only when the server supports it (as for inlay hints and codelens).
