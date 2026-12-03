## Claude Notes

### Running Claude Code

Arguments the wrapper does not own are forwarded to `claude` unchanged, so
`claude-container -p "run the tests"` and `claude-container resume --last` keep
their meaning. `claude-container --container-shell -c 'make test'` runs Bash
instead of Claude. A shell alias can stand in for the CLI:
`alias claude=claude-container`.

### Provider mode and Claude's own traffic

- The `api` method forwards a host `ANTHROPIC_API_KEY` by name with the
  `anthropic-api` profile only, never with `anthropic-account`. Offline and
  unrestricted sessions get no key unless `CLAUDE_CONTAINER_ENV_VARS` lists it
  in unrestricted mode. No key is copied into the image or the policy.
- Account sign-in (`claude-container auth login --claudeai`) needs no API key.
  Its host browser steps are outside container enforcement. SSO and
  third-party clouds or gateways need separately reviewed profiles.
- Provider startup turns off nonessential traffic, the updater, telemetry and
  error reporting, account MCP connectors and artifacts. Documentation lookups
  and runtime plugin downloads stay blocked unless a feature profile allows
  them. Changing Claude's writable settings cannot add network destinations.

### Approval bypass

`CLAUDE_YOLO=1` adds `--dangerously-skip-permissions` to that session, in
either state mode. It accepts `1/true/yes` and `0/false/no` in any case; empty
means disabled, and an invalid value stops the launch before image operations.
Shell mode never adds the flag. Disabling YOLO does not neutralize native flags
or saved permission settings. Use it only when the container and its mounts are
a trusted environment: `CLAUDE_CONTAINER_NETWORK` still sets the network
boundary, which YOLO and Claude's settings cannot widen.

### Toolchains and Claude

The wrapper never edits memory files or installs skills. To have Claude use
the toolchain library, add one line to the project's or your global
`CLAUDE.md`:

```markdown
Read /toolchains/toolchains.md before using or looking for build tools.
```

Recipes cannot set Claude's own variables: `CLAUDE_CONTAINER_*`,
`CLAUDE_CONFIG_DIR`, every `CLAUDE_CODE_` and `ANTHROPIC_` variable (for
example `ANTHROPIC_BASE_URL`), `DISABLE_TELEMETRY`, `DISABLE_AUTOUPDATER`,
`DISABLE_ERROR_REPORTING` and `ENABLE_CLAUDEAI_MCP_SERVERS`. A toolchain
installed by another wrapper that sets one keeps working here without that
variable, with a warning.

### Image

The image pins Claude Code (the policy's `tested.cli`) and sets
`DISABLE_AUTOUPDATER=1`; `tests/test_image_pins.py` enforces both. `nano` is the
editor, so `/memory` works inside the container.
