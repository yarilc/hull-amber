# Design

## Context

See proposal.md for the motivation.

**The plan** (`python3 -I ../sandbox-container/tools/propagate.py . sandbox-ref-38 sandbox-ref-54`, dry run):
- 36 modified, 3 added and 12 removed shared files; no "not adopted" file;
- `docs/network-contract.md` with 2 references moved and 13 kept;
- rendered docs: `README.md` and six guides;
- 17 review lines;
- 18 reference changes;
- checklist: unit `tests.test_reference_copy tests.test_alignment tests.test_agent_profile`, then `--setup-runtime`, `--qualification`, `--wrapper`, the default mode and `--network`, all in full, because `network/agent_profile.py` changed in the range;
- `Prepare in the session:` the engine image;
- `Images needed:` `localhost/claude-code:latest` and `localhost/claude-guard-toolchain:development`;
- one `migration:` line, for `--wrapper`.

`--apply` refuses a tree with uncommitted changes, and this change directory is one.

**The current files:**
- `README.md` has 1553 lines. A render with Claude's profile against the `sandbox-ref-54` templates gives a 117-line `README.md` plus the guides.
- The rendered set covers installation, network modes, the API key, `CLAUDE_CONFIG_DIR`, worktrees, toolchains, mirrors, security, macOS and Windows.
- It has no text on:
  - subscription and OAuth sign-in;
  - the permission bypass (`CLAUDE_YOLO`, `--dangerously-skip-permissions`);
  - the documentation MCP host;
  - telling the agent about its toolchains.
- `agent/readme-notes.md` does not exist; the templates include it as `AGENT_NOTES` when present.
- `claude-container.sh` equals the reference's `sandbox-ref-38` entry under Claude's name. The `sandbox-ref-54` entry adds a six-line Darwin dispatch.

**The tests:**
- `tests/test_network_runtime.py` has 25 cases. `docs/launcher-test-map.md` assigns 19 to the reference's coverage, marks 1 obsolete (`test_documented_toolchain_examples_in_an_offline_session`: the bundled catalog it adds by name is gone since `sandbox-ref-49`) and keeps 5 for Claude:
  - `test_actual_claude_bash_tool_with_synthetic_messages_api`;
  - `test_cli_permission_modes_and_optional_controls_both_state_modes`;
  - `test_guarded_arguments_stdin_status_and_tty_both_state_modes`;
  - `test_leftover_delegation_opt_in_and_other_values`;
  - `test_tls_destination_binding_controlled_profiles`.
- Its installation copies a hand-written list (`:92`) that lacks `launcher/macos/guest.py`.
- The shared `tests/test_guard.py` imports `NetworkRuntime` from it and builds its harness as `NetworkRuntime('test_provider_uses_real_proxy_and_cleans_resources')`, so that method must exist.

**The specs.** Claude's requirements were compared with the reference's at `sandbox-ref-38` and `sandbox-ref-54`, after mapping the profile names:
- 17 modified requirements still equal the reference's `sandbox-ref-38` text;
- 19 are new, 7 of them for `macos-launcher`;
- 6 differ in Claude's own wording;
- "First-user setup and migration guidance" exists only in the reference.

**The session.**
- Podman 6.2.0 engine with the `cgroupfs` cgroup manager, network open.
- No Claude images are prepared.
- The session cannot nest a rootless engine: `newuidmap` fails, so engine-image cases fail when the image exists (`sandbox-ref-54` record of `sandbox-container`).

## Goals / Non-Goals

**Goals:**
- Claude's shared files, manifest and entry match `sandbox-ref-54`.
- The rendered documentation plus `agent/readme-notes.md` carry every Claude-specific fact the old `README.md` held.
- Claude's specs state the `sandbox-ref-54` behavior with Claude's names.
- Claude's runner and suites follow the narrow perimeter.
- The checklist's runtime modes run in this session with Claude's images.

**Non-Goals:**
- Copying Claude's parity row into the reference and the other wrappers: done once after the five adoptions.
- The engine image and its cases, which this session cannot run.
- Changes to Claude's image inputs, profile or policies.

## Decisions

### D1. Order of the steps

1. Stash this change directory, run `--apply`, and restore the directory. The tool also renders the docs, without notes at that point.
2. Copy the `sandbox-ref-54` entry under Claude's name.
3. Write `agent/readme-notes.md`, then re-render with `python3 -I ../sandbox-container/tools/render_docs.py --target . --tag sandbox-ref-54`. `--check` holds the result.
4. Apply the migration, the review lines and the guidelines.
5. Build the images, run the checklist, record.

### D2. What moves to `agent/readme-notes.md`

Only Claude-specific facts that the rendered set does not state:
- subscription and OAuth sign-in through `CLAUDE_CONFIG_DIR`;
- `CLAUDE_YOLO` and the permission bypass with its limits;
- the documentation MCP host and how the provider policy admits it;
- what to tell Claude about the toolchain library.

Before deleting the old text, each section of the old `README.md` is mapped to where its content now lives:
- the rendered `README.md` and guides;
- `docs/setup.md` and `docs/network-contract.md`;
- the reference's documents;
- the notes.

A fact without a home goes to the notes. The mapping goes into the validation record as a table, one row per old `##` section.

### D3. Specs

Each changed requirement takes the reference's `sandbox-ref-54` text with Claude's names:
- `claude-container`, `CLAUDE_CONTAINER_*`, `CLAUDE_CONFIG_DIR`, `/claude-home`;
- `localhost/claude-code`, `claude-egress`, `claude-guard-toolchain`, `io.claude-container`.

The six requirements with Claude's own wording use a line-level three-way merge: Claude's changes against `sandbox-ref-38`, applied to `sandbox-ref-54`. Five lines changed on both sides and were resolved by hand:
- **Provider preparation:** Claude always has authentication methods, so the condition "when authentication methods exist" goes.
- **Enforcement:** "agent code" stays, also in the new Apple Silicon scenario.
- **Toolchain command:** "agent session" stays.
- **Isolation documentation:** points to `docs/security.md` with Claude's provider and destination-filter wording.
- **Worktree:** "Claude starts in".

Other decisions:
- **References to the reference:** "as the reference does by default", "on a reference installation" and "from the reference checkout" become Claude's own wording.
- **Not ported:** "First-user setup and migration guidance", a reference-only requirement.
- **The new `macos-launcher` capability** takes the reference's purpose and seven requirements.
- **"Release catalog of reviewed recipes"** is removed with the reference's reason and migration.
- **One inherited warning:** "Launch inputs on SELinux hosts" (607 characters) warns under `--strict`, as it does in the reference. Claude's main specs already carry such warnings.

### D4. The narrow perimeter

- **`tests/run-runtime.sh`:** `--wrapper` runs `test_wrapper.py`.
- **`tests/test_network_runtime.py`:**
  - keeps the five cases the map keeps for Claude, and `test_provider_uses_real_proxy_and_cleans_resources`, which `tests/test_guard.py` instantiates by name, with every helper they or `tests/test_guard.py` use;
  - removes the other 18 reference-covered cases, the obsolete catalog case, and the helpers only they used (`engine_budgets`, `remove_toolchain_on_cleanup`, `start_session`);
  - copies every path of `qualification_records.SHARED_CODE` into its installation (with the guard files it builds itself), as the reference's `sandbox-ref-53` suites do;
  - gives the workspace a random suffix.
- **`tests/test_runtime.py`:** a random workspace suffix in both classes, the session-engine listing on the run's prefix, and `TMPDIR` on the native volume in `RuntimeTests`.
- **`AGENTS.md`:**
  - "Testing Guidelines" opens with the adoption checklist and the wrapper's own modules;
  - "Project Structure" gains the macOS entry paragraph and drops `setup/mirror-catalog/`;
  - the platform sentence names Apple Silicon Podman Machine Linux aarch64, as in the reference.
- **`docs/network-contract.md:231`:** cites the reference's case.

### D5. Images

- **The guard toolchain:** built from the shared `network/guard-build.Containerfile` as `localhost/claude-guard-toolchain:development`, as Claude's README documents. With identical inputs the engine's cache can reuse the reference's layers.
- **The runtime image:** built with `CLAUDE_CONTAINER_NETWORK=unrestricted CLAUDE_CONTAINER_MAINTENANCE=1 ./claude-container.sh --container-build` from the pinned `Containerfile` (Claude Code 2.1.325).
- **The engine image:** not built. The session cannot run nested engines, and its presence would turn offline sessions into engine qualifications that fail here.

### D6. Verification in the session

- **Static checks:** `git diff --check`, `bash -n` on the entry and the agent part, `bash ../sandbox-container/tools/shellcheck.sh .`, the render check and the Python 3.9 compile of the changed tests.
- **Unit checks:**
  - the checklist's unit entry on the host;
  - Claude's unit discovery in Docgen;
  - `tests.test_reference_copy` proves the byte identity.
- **Runtime modes** in two waves on Haiku subagents (`--qualification`, `--network`, default; then `--wrapper`, `--setup-runtime`). Load failures are rerun alone.
- **Expected unavailable checks:**
  - the offline `--setup-runtime` case and the engine-image cases (no nested engine);
  - `tools/powershell.sh` (pinned image not prepared);
  - the budget cases on `cgroupfs`.

### D7. Parity

The tool moves the "Contract adoption" cells of Claude's row and of the reference row. Claude's "Real enforcement" cell gains this adoption's results. The copy of Claude's row into the other five repositories waits until the five adoptions are merged, so concurrent adoptions do not conflict.

## Risks / Trade-offs

- **[A Claude-specific fact is lost with the old `README.md`]** → The section map in the record shows where each old section's content lives (D2). The old file stays in Git history.
- **[A merged requirement drops Claude's wording or the reference's change]** → Each of the six merges is reviewed against both inputs, and strict validation of the change runs.
- **[Trimming `test_network_runtime.py` breaks `test_guard` or the kept cases]** → Unit discovery imports it in Docgen, and `--network` runs the six kept cases.
- **[The image build fails on network or pins]** → The runtime modes are recorded as unavailable with the reason, and move to the release's `adoption-run.sh`.

## Migration Plan

Rollback is a revert of the adoption merge. Claude's installations refresh with `--container-setup` after the merge. The operator pushes.
