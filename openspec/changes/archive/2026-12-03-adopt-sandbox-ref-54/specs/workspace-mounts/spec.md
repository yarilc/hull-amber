## MODIFIED Requirements

### Requirement: Document parent-directory usage and access scope
Wrapper help SHALL list `--container-git-worktree` and explain the parent mount. `README.md` SHALL show concise worktree invocation, and the linked `docs/security.md` guide SHALL show usage from a worktree root, shell-mode composition, the mounted and initial paths, direct parent selection, writable sibling access, and the limitation for Git references outside that parent.

#### Scenario: Read documented worktree usage
- **WHEN** a user reads the worktree instructions in `README.md` and `docs/security.md`
- **THEN** an example changes directory to `/path/to/root/main` and invokes the wrapper using its managed command or absolute path
- **AND** the text explains that `/path/to/root` is mounted read/write while Claude starts in `/path/to/root/main`
- **AND** it explains that sibling contents become writable, no Git root detection occurs, and references outside the parent are not exposed by this option
- **AND** an example shows shell-mode composition where applicable (`--container-shell` on agent wrappers, `-c` on the shell wrapper)

#### Scenario: Discover the option in wrapper help
- **WHEN** the caller runs `--container-help`
- **THEN** help lists `--container-git-worktree` and describes mounting the parent of the current directory
