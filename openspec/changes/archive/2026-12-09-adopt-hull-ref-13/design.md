# Design

## Decisions

1. **Shared code stays byte-identical to the tag.** `python3 -I
   tools/propagate.py ../hull-amber hull-ref-12 hull-ref-13 --apply` creates
   `adopt-hull-ref-13` and copies the shared files, the manifest and the
   rendered documents. No shared file is hand-edited here; a defect goes to
   `hull-core` first.

2. **Help text moves, it is not rewritten.** The two `printf` strings of
   `agent_help` are copied verbatim, without quotes, to `agent/help.txt`
   (LF, ASCII). The function is deleted, `tools/render_docs.py` re-renders
   `help/` with that text, and `--check` proves the files are current. The
   alignment test's `AGENT_HELP_HOOK` scan is the guard against a leftover
   function.

3. **OpenSpec is an operator toolchain, never an image package.** The
   `Containerfile` keeps the pinned base digest, the Debian HTTPS bootstrap,
   the package list and the pinned Claude Code CLI. It drops
   `ARG OPENSPEC_VERSION`, the build-only `NODE_EXTRA_CA_CERTS` export and the
   OpenSpec npm install. The wrapper tests assert `openspec` is absent:
   `test_image_pins.py` rejects reintroduced strings, `image-smoke.sh` exits
   when `command -v openspec` succeeds, and `tests/test_runtime.py` requires
   `! command -v openspec`. The `runtime-image` delta keeps the pinned agent
   CLI rule that the reference does not need.

4. **No shared host OpenSpec directory.** `native.shared_dirs` becomes empty
   and `AGENT_SHARED_DIRS` becomes `()`. The family reserved-path table,
   already synced from the reference, lists no shared directory for this
   wrapper, so `tests/test_alignment.py` passes only after both edits. The
   `persistent-state` delta replaces the old shared-OpenSpec requirement with
   the wrapper's Claude configuration names; `AGENTS.md` and `docs/setup.md`
   drop the stale statement too.

5. **Stale hand-written lists only.** `tests/test_reference_copy.py` skips
   `setup/family-paths.json` in the identifier scan, as the shared alignment
   test does, and `tests/test_setup_wrapper.py` expects `Session options:` in
   the re-rendered help. No other hand-written list is changed.

6. **Delta specs are adapted, not renamed wholesale.** Reference deltas whose
   capabilities exist here are copied from the tag. `HULL_CORE_*` names become
   `HULL_AMBER_*` or `CLAUDE_CONFIG_DIR`; reference requirement names that
   differ from this wrapper's main spec (`Shell containers ...`,
   `Shared shell state by default`) are aligned with the local names. Wrapper
   capabilities absent from the main spec (`Bounded agent hooks`,
   `Static agent help text`, `Schema 3 recipes`) are added. Capabilities marked
   "not in target" by the propagation plan are left out.

7. **Session-limited checks are recorded, not treated as defects.** Images
   `localhost/hull-amber:latest` and
   `localhost/hull-amber-guard-toolchain:development` are absent and `podman`
   cannot pull from `localhost`, so every runner mode is unavailable here.
   The two provider cases of `test_wrapper.py` also fail unchanged on `main`
   because this session is an ineligible restricted platform; they are not
   caused by the adoption.

## Spikes

None. The propagation dry run answered the only open question — which shared
files, documents and review lines the tag touches — before the change began.
