# opkg CLI reference

Authoritative source: <https://openpackage.dev/docs>. **Local installed CLI may lag** — confirm flags with `opkg <cmd> -h` for the version actually installed before running anything not listed below.

## install

Install one package, or every dependency from the workspace manifest if no arg.

| Flag | Effect |
|---|---|
| `-g, --global` | Install into `~` instead of cwd |
| `--platforms <p…>` | Restrict output to listed platforms (cursor, claude, opencode, codex, …) |
| `--skills <names…>` | Subset: install only matching skills |
| `--agents <names…>` | Subset: install only matching agents |
| `--commands <names…>` | Subset: install only matching commands |
| `--rules <names…>` | Subset: install only matching rules |
| `--plugins <names…>` | Subset: install only specified marketplace plugins |
| `-i, --interactive` | TUI picker |
| `--force` | Overwrite existing files |
| `--conflicts <strategy>` | `namespace`, `overwrite`, `skip`, `ask` |
| `-n, --namespace [prefix]` | Force namespace prefix on resources (avoids cross-package collisions) |
| `--dev` | Record under workspace `dev-dependencies` |
| `--remote` | Skip local sources, fetch fresh |
| `--local` | Skip remote, use cached/local only |
| `--profile <name>` / `--api-key <key>` | Auth for private packages |
| `--cwd <dir>` | Operate in another directory |
| `--dry-run` | Preview without writing — use this before any install into a workspace with existing platform dirs / managed files |

Source forms: `<name>`, `<name>@<ver>`, `gh@<owner>/<repo>[#<branch-or-sha>]`, `https://github.com/...`, `git@host:repo.git`, `<local-path>`, `<scope>/<name>`. Pin `gh@…#<sha-or-tag>` over moving branches when committing into a workspace manifest.

## uninstall

Remove a package's installed files from the workspace.

| Flag | Effect |
|---|---|
| `-g, --global` | Uninstall from `~` |
| `-i, --interactive` | TUI picker |
| `-r, --recursive` | Also uninstall embedded child packages |
| `--dry-run` | Preview without writing |

Bundled `dependencies` are NOT removed automatically (use `--recursive` for child packages).

## list

Show installed packages and resources. Flag set drifted between versions — current upstream uses `-g`/`--project` rather than `-s/--scope`. Confirm with `opkg list -h`.

| Flag | Effect |
|---|---|
| `-g, --global` | List global scope only (current opkg) |
| `--project` | List project scope only (current opkg) |
| `-s, --scope <scope>` | `project` / `global` (older opkg, default: both) |
| `-d, --deps` | Full dependency tree (transitive) |
| `-f, --files` | Show every output file path |
| `--flat` | List packages at root level without nesting |
| `-t, --tracked` | Only tracked resources |
| `-u, --untracked` | Only untracked |
| `--platforms <p…>` | Filter by platform |

## new

Create a package skeleton.

| Flag | Effect |
|---|---|
| `--scope <scope>` | `root` (cwd) / `project` (`<cwd>/.openpackage/packages/`) / `global` (`~/.openpackage/packages/`, default). Single-letter aliases `r/p/g`. Older opkg also accepted `local` for `project`. |
| `--path <path>` | Custom location, overrides `--scope` |
| `--from <source>` | Fork from an existing package (name, `gh@owner/repo`, or path) |
| `-f, --force` | Overwrite existing |
| `--non-interactive` | Skip prompts, use defaults |

## add

Add files to a mutable package source. Syntax differs by version — **always run `opkg add -h` first** to detect:

- If help shows `--to`: use new form `opkg add <path> --to <pkg> [--copy|--platform-specific]`.
- Otherwise: use positional `opkg add <pkg> <path> [--platform-specific]`.

Don't guess — both forms run, but the wrong one silently misroutes the input.

| Flag | Effect |
|---|---|
| `--platform-specific` | Save platform-pinned variants from a platform subdir input |
| `--to <name>` (newer opkg) | Target package |
| `--copy` (newer opkg) | Copy files instead of recording a dependency. **Only safe when source is loose files / not already an opkg package** — if it is, declare a dep instead. |

## remove (`rm`)

Remove files or dependencies from a package source.

| Flag | Effect |
|---|---|
| `--from <name>` | Source package (defaults to workspace) |
| `--force` | Skip confirmation |
| `--dry-run` | Preview |

## Other commands

For flags and version availability, run `opkg <cmd> -h`:

- `save` — push-only: workspace edits → package source (newer opkg). Treat as a *deliberate exception* to "platform dirs are derived"; don't normalize hand-editing.
- `sync` — bidirectional: `--push` / `--pull` / `--conflicts <workspace|source|skip|auto>`. Use when both sides moved or you're not sure which way to go.
- `set` — updates `openpackage.yml` fields. Includes `--ver`, `--name`, `--description`, `--keywords`, `--author`, `--license`, `--homepage`, `--private <bool>`, `--platforms <p…>` (set platform constraints on the package), `--no-platforms` (clear), `--non-interactive`.
- `pack` / `publish` — snapshot to local registry / push to remote. Bump version with `opkg set --ver` first. `publish --local` ≡ `pack` on newer versions.
- `move` — rename/relocate a package between scopes (newer opkg).
- `search`, `view` / `show` — discover/inspect packages.
- `login`, `logout`, `configure` / `config` — device-flow auth and profiles. `--profile <name>` for non-default profile.

## Global flags

| Flag | Effect |
|---|---|
| `--cwd <dir>` | Run in a different working directory (use this to keep opkg from walking up into user-managed trees like `~/dotfiles/`) |
| `-h, --help` | Per-command help |
