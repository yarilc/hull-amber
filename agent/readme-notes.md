## Claude Notes

### Running Claude Code

Arguments the wrapper does not own are forwarded to `claude` unchanged, so
`hull-amber -p "run the tests"` and `hull-amber resume --last` keep
their meaning. `hull-amber --hull-shell -c 'make test'` runs Bash
instead of Claude. A shell alias can stand in for the CLI:
`alias claude=hull-amber`.

More details are in [docs/claude.md](docs/claude.md):

- [Provider mode and Claude's own traffic](docs/claude.md#provider-mode-and-claudes-own-traffic)
- [Approval bypass](docs/claude.md#approval-bypass)
- [Toolchains and Claude](docs/claude.md#toolchains-and-claude)
- [Image](docs/claude.md#image)
