# Bootstrap and the ByteVim namespace

- The init chain order in `lua/config/init.lua` is load-bearing. `utils` loads first, so that `_G.ByteVim` exists. `colorscheme` loads last, so that it overrides plugin highlights. Keep this order.
- A shared helper goes in `lua/utils/<name>.lua`. The metatable in `lua/utils/init.lua` makes it available as `ByteVim.<name>` with no registration step.
- Put cross-file helpers on `ByteVim` and add no other globals (ADR-0003).
- When `ByteVim.<name>` has no module, the result is an error, not `nil`. Use `pcall` to make an optional check.
