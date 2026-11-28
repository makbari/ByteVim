# Plugin specs and filetype packs

- A plugin spec for a topic goes in the plugin group file for that topic, in `lua/plugins/<group>.lua`.
- Language or framework support goes in a filetype pack, `lua/plugins/extras/<lang>.lua`. Filetype packs are **not** imported automatically: add `{ import = "plugins.extras.<lang>" }` to the `spec` list in `lua/config/lazy.lua`.
- A filetype pack extends `opts.servers`, the treesitter parsers and the mason `ensure_installed` list with `opts = function(_, opts) ... end`, so it does not replace the lists of other packs.
- `lua/config/lazy.lua` disables the runtime `ftplugin` and `syntax` plugins, so Neovim ignores files in `ftplugin/`. Put per-filetype settings in an autocmd or a filetype pack.
- The lazy.nvim lockfile is in `stdpath("data")`, outside this repo. This repo does not commit pinned plugin versions.
