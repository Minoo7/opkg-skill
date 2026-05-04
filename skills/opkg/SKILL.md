---
name: opkg
description: Use when user mentions opkg, openpackage, openpackage.yml, .openpackage/, or asks to package, install, share, sync, migrate, publish, or fan out AI-agent config (skills, commands, agents, rules, MCP) across coding tools. Also use when user wants to turn existing Claude/Cursor/OpenCode/Codex config into a reusable package, install agent skills from GitHub, compose packages, or make one tool's agent config portable to another. Do NOT trigger only because the user is editing files inside `.claude/`, `.cursor/`, `.opencode/`, `AGENTS.md`, or MCP files — those dirs can be hand-rolled, repo-local, or dotfiles-managed. Trigger for platform-dir edits only when intent includes portability, reuse, packaging, migration, install, publish, or cross-tool fan-out. Never treat paths under `~/dotfiles/` (or any user-managed dotfiles repo) as writable opkg targets — those are read-only from the agent's side. If the user explicitly says "no opkg, just edit X", yield. opkg is the canonical cross-platform package manager for AI agent configuration when packaging is wanted; not a forced default for every config edit.
---

# opkg — universal AI agent config package manager

## Core idea

opkg packages **AI agent configuration** the way npm packages JS: rules, slash commands, subagents, skills, MCP server configs, and `AGENTS.md` rules live in one canonical package, and `opkg install` fans the contents out to every detected platform's expected on-disk layout. One source → many platforms.

Read this once and the rest follows:

- A **package** is a directory containing `openpackage.yml` plus standard subdirs: `rules/`, `commands/`, `agents/`, `skills/`, `root/`, optional `AGENTS.md`, optional `mcp.jsonc`.
- A **workspace** is any directory where you `opkg install`. Two scopes: project (cwd, default) or global (`-g`, writes under `~`).
- A **platform** is a target tool (Claude Code, Cursor, OpenCode, Codex, etc. — see `opkg install -h` for what your installed CLI version recognizes; the list grows). opkg auto-detects by directory presence (`.claude/`, `.cursor/`, …) or accepts explicit `--platforms`.
- The platform directories under a workspace (`.claude/skills/...`, `.cursor/skills/...`) are **derived output**, not sources. Edit the package, run `opkg install`. Hand-editing platform dirs is an anti-pattern — those edits get clobbered or stay un-tracked. (The newer `opkg save` exists as a *deliberate exception*: it pulls workspace edits back into the package source. Use it only when you've intentionally edited a derived file and want to promote the change; don't normalize hand-editing.)

## Manifest disambiguation — read this once

`openpackage.yml` exists in two roles. Don't confuse them:

- **Package manifest** at `<package>/openpackage.yml` — declares "this dir IS a package", sets `name`, `version`, and may list `dependencies:` (other packages this package wants installed alongside it transitively).
- **Workspace manifest** at `<workspace>/.openpackage/openpackage.yml` — declares "this dir CONSUMES packages", lists `dependencies:` that bare `opkg install` should resolve and fan out into platform dirs.

When a user says "add a dependency", confirm which manifest:
- "Make my project install X on bootstrap" → workspace manifest (`<cwd>/.openpackage/openpackage.yml`).
- "Make my package @minoo/foo bundle X transitively" → package manifest (`~/.openpackage/packages/@minoo/foo/openpackage.yml`).

## Two non-negotiable principles

These override anything else in this skill if there's tension.

### 1. Dependencies over copies

If a piece of content already lives in an opkg package — your own, a teammate's, an upstream's — **reference it as a dependency**, never copy its files into another package. opkg's `dependencies:` field is the canonical reuse mechanism. Copying creates drift; deps stay in sync.

| Situation | Right move | Wrong move |
|---|---|---|
| Want upstream's published skill set in this project | Add to **workspace manifest** under `dependencies:`, run `opkg install` | `opkg add` to vendor their files into your package |
| `@minoo/nextjs` should bundle `@minoo/essentials` content | List `@minoo/essentials` under `@minoo/nextjs`'s **package manifest** `dependencies:` (transitive install) | `opkg add` essentials' files into nextjs |
| Teammate wants the same agent setup as you | Commit your repo's workspace manifest; teammate runs bare `opkg install` | Send a tarball, copy `.cursor/` between repos |
| Forking upstream to diverge | Fork the source, rename (e.g. `@minoo/<name>-fork`), publish | Copy upstream into your package and edit in place |

`opkg add` is for **authoring**: ingesting platform-dir files (`.cursor/rules/...`, `.claude/skills/...`) into a fresh package's universal layout the *first time*, OR copying loose files into a package source you own. The `--copy` flag is *only safe when the source is not already an opkg package* — if it is, declare a dep instead.

### 2. Personal/sharable packages live under the active profile's scope

Default profile in `~/.openpackage/config.jsonc` declares a `defaults.scope` (e.g. `@minoo`). Author personal/sharable packages under that scope:

```bash
opkg new <profile-scope>/<name>            # uses configured scope
# retrofit an unscoped package before first publish:
opkg set <name> --name <profile-scope>/<name>
```

If `defaults.scope` is unset, ask the user which scope to use; don't bake one in. Renaming is cheap before the first `opkg publish`; expensive after.

## Before installing from an arbitrary URL: peek and check trust

When the user hands you a GitHub URL or `gh@<owner>/<repo>` and says "install this with opkg", **don't immediately run `opkg install`**. Inspect the repo first.

**Shape check (what is it?):**
- Has `openpackage.yml`? → opkg-shaped, install normally.
- Has `skills/`, `commands/`, `agents/`, `rules/`, `.claude-plugin/`, `.claude/`, `.cursor/` but no `openpackage.yml`? → fan-outable but not an opkg package. Use the wrapper recipe (sandbox → inspect outputs → `opkg new` → `opkg add` → manifest), not `opkg install <gh@...>` directly. See `references/recipes.md` "Wrap a non-opkg agent-config repo".
- Has `mcp.jsonc`, an `mcp.json` snippet, or describes itself as an MCP server in the README? → it's (also) an MCP. See "When the package contains an MCP" below.
- README recommends a different installer (`npx <x> setup`, install script, etc.)? → upstream has a blessed setup path. **Prefer it over a blind `opkg install`**, then wrap its outputs as a `<scope>/<name>` package — see `references/recipes.md` "Wrap an upstream installer".
- None of the above? → not an AI-agent-config repo. opkg isn't the right tool; tell the user.

**Trust check (is it safe to run?):**
- Read what the package would actually do *before* installing. Look for: arbitrary shell in `commands/*.md` bodies, MCP server `command:` and `args:` fields that exec scripts, install scripts the upstream wants run, hooks under `.claude/hooks/`. Surface anything that surprises a reader.
- If installing would auto-run an upstream script (some installers do), require user consent. Don't pipe random installers into a real shell — sandbox first (`mkdir -p /tmp/<x>-test && cd /tmp/<x>-test && <installer>`).
- Pin: prefer `gh@owner/repo#<sha-or-tag>` over a moving branch ref when committing the dep into a workspace manifest.

Tell the user the shape + trust findings before any write.

## When the package contains an MCP

opkg's fan-out covers `skills/`, `commands/`, `agents/`, `rules/`. **MCP entries are different**: they're a JSON snippet that needs to live in some MCP config — workspace-local `.mcp.json`, Claude's `~/.mcp.json`, Cursor's `mcp.json`, OpenCode's `opencode.json` mcp block, etc.

When you detect an MCP component, **don't silently merge or write the entry**. Ask the user *which* MCP file (or "skip"):

> "This package ships an MCP server entry. Where do you want it wired?
>
> (a) workspace-local — `<cwd>/.mcp.json` (project-scoped, committable)
> (b) one specific tool's user-global config — Claude / Cursor / OpenCode / Codex / Kilo / etc.
> (c) skip MCP wiring entirely and just install the skills/agents/commands"

For (a) edit the project-local file; for (b) edit only that tool's MCP file; for (c) `opkg install --skills … --agents … --commands …` to subset.

If the package is an MCP *only* (no skills/commands/agents/rules), opkg is the wrong tool — say so and let the user wire the MCP entry directly.

If the payload looks like "MCP-primary + a token skill" (one trivial demo skill alongside a real MCP server), default to MCP wiring + `--skills`-skip rather than full install. Confirm with the user.

**Never bake secrets into the package.** API keys, tokens, OAuth credentials never go into `mcp.jsonc`, `openpackage.yml`, or any file that might `opkg publish`. Replace with `${ENV_VAR}` references and document the env var in the package README. Same rule when capturing an MCP snippet from an upstream installer's output: redact before saving.

**Never write to `~/dotfiles/`** (or any user-managed dotfiles repo). That tree is owned by Stow / sync scripts. Even when CLAUDE.md mentions a dotfiles path as a "config of record", treat read-only. opkg outputs go in opkg's own dirs or per-tool config dirs *outside* the dotfiles tree. If the user wants the change in their dotfiles, they edit it themselves and sync scripts distribute.

## Safe-write preflight

Before any `opkg install` that would write into a workspace with **existing** platform dirs, `.mcp.json`, or unknown managed files: run `opkg install <pkg> --dry-run` (or `opkg list --files` if `--dry-run` isn't supported in the installed version) and surface what would change. Confirm with the user before applying when the diff touches existing files.

Skip the preflight only on a clean workspace where you're authoring fresh.

Prefer **explicit `--platforms`** over creating empty marker dirs to coerce auto-detection. Empty dirs persist and silently change future installs.

## Source resolution (where `opkg install <name>` looks)

opkg's architecture is **path-based source-of-truth**: every dep resolves to a concrete filesystem path. Four index source types (per upstream `constants/index.ts`):

| Source type | Path | Mutability |
|---|---|---|
| `project` | `<cwd>/.openpackage/packages/<name>/` | **mutable** (`opkg add`/`remove`/`save` work) |
| `global` | `~/.openpackage/packages/<name>/` | **mutable** |
| `registry` | `~/.openpackage/registry/<name>/<version>/` | **immutable** (snapshots from `opkg pack`) |
| `git` | `~/.openpackage/cache/git/...` | **immutable** (cloned/cached upstream) |

**Mutability rule** — registry and git-cached packages are immutable: `opkg add`/`remove`/`save` against a name resolved from those paths fails with "Registry packages are immutable." If you need to mutate, work against the project- or global-mutable copy, then `opkg pack` to publish a new immutable snapshot.

Resolution order (until match): project → global → registry → remote registry at openpackage.dev (auto-pull, login for private). Constrain with `--local` (skip remote) or `--remote` (skip local). Source forms: `<name>`, `<name>@<version>`, `<scope>/<name>`, `gh@<owner>/<repo>[#<branch-or-sha>]`, `https://github.com/...`, `git@host:repo.git`, local path.

For private packages: `opkg login` (device flow), then `opkg install <pkg>` resolves via the stored profile. `--profile <name>` for non-default profile, `--api-key <key>` to override per-call. See `references/recipes.md` "Install a private package".

## Workspace state files

`opkg install` manages two files under `<cwd>/.openpackage/`:

- `openpackage.yml` — workspace manifest. Lists `dependencies:` so a teammate runs bare `opkg install` and reproduces the setup.
- `openpackage.index.yml` — managed file mapping each package source-file to every output target. Lockfile equivalent. Don't hand-edit. Commit for reproducibility.

User-global counterparts live under `~/.openpackage/`.

## Authoring a new package

1. `opkg new <scope>/<name>` (scope from `defaults.scope`; e.g. `@minoo/<name>`). `--scope` picks where the source lives: `global` (default, `~/.openpackage/packages/`), `project` (`<cwd>/.openpackage/packages/`), or `root` (cwd itself becomes the package). Older opkg also accepted `local` as alias for `project`; current versions reject it. Single-letter aliases `r/p/g`. Optional `--from <source>` to fork from an existing package, gh ref, or path.
2. Add content. Two paths:
   - **Ingest existing platform files** (one-time migration): `opkg add <pkg> <path-to-platform-dir-or-file>`. opkg converts platform-specific paths back to the universal layout. **`--copy` is for this case (source is loose files).** Don't reuse if the source already lives in another opkg package — declare a dep instead.
   - **Author universal files directly**: create files under `<package>/skills/<name>/SKILL.md`, `<package>/commands/<name>.md`, etc.
3. Compose by referencing other packages, never by copying. In `openpackage.yml`:
   ```yaml
   name: "<scope>/<name>"
   version: 0.1.0
   dependencies:
     - name: "<scope>/essentials"
       version: ^1.0.0
     - name: gh@<owner>/<other-pkg>#<sha-or-tag>
   ```
4. Per-platform overrides via frontmatter or filename markers — see `references/recipes.md` "Per-platform variants".
5. Test, version, snapshot/publish — see `references/recipes.md` "Pin a version" and "Publish to remote registry".

## When something goes wrong: rollback

After a bad install, **don't `rm -rf` the materialized files manually** — opkg's index will go stale and future installs may misbehave.

```bash
opkg list <pkg> --files                          # see what was written
opkg uninstall <pkg>                             # canonical removal
git checkout HEAD -- .openpackage/ .mcp.json     # restore tracked state
opkg install                                     # reapply workspace manifest from clean
```

If the workspace index itself got corrupt: delete `<cwd>/.openpackage/openpackage.index.yml` and re-run `opkg install` to regenerate.

## Pitfalls and gotchas

- **`-g/--global` is workspace scope, not "install everywhere".** Writes to `~/.claude/`, `~/.cursor/`, etc. — your personal toolbelt across every project. Project installs are workspace-local.
- **Prefer `--platforms` over marker dirs.** Empty `.cursor/` etc. silently changes future installs.
- **`dev-dependencies` are top-level only**, like npm. Transitive deps install only from `dependencies:`.
- **Frontmatter overrides apply per-platform.** A single source file with `openpackage:` frontmatter can produce different bodies/metadata on Claude vs Cursor vs OpenCode.
- **`opkg add` syntax differs by version.** Run `opkg add -h` first; if help shows `--to`, use the new form (`opkg add <path> --to <pkg> [--copy]`); else use positional (`opkg add <pkg> <path>`). Don't guess.
- **`opkg sync` ≠ `opkg save`.** `save` is push-only (workspace edits → package source). `sync` (newer opkg) is bidirectional with `--push` / `--pull` / `--conflicts <workspace|source|skip|auto>`. Use `sync` when both sides moved or you're unsure.
- **Conflict resolution is flat.** Two deps wanting different versions of a third are resolved by adding a single override to the top-level workspace manifest. See `references/recipes.md` "Resolve a version conflict".

## When opkg is *not* the right tool

Editor/shell dotfiles (Stow / chezmoi), generic JS/TS deps (npm/bun), project source code (git), one-off throwaway prompts, MCP-only repos with no skills/commands/agents/rules. Rule of thumb: if "would I want this elsewhere?" is yes AND the content is AI-agent-config, package it. Otherwise pick the right tool.

## When the user says "no opkg"

If the user explicitly opts out — "just edit `.cursor/rules/foo.md` directly" or "don't make this an opkg package" — yield. State the trade-off briefly (no fan-out, edits won't sync), then do what they asked. The principles above are defaults, not vetoes.

## Looking up specifics

- Full CLI reference: `references/commands.md`
- End-to-end workflows: `references/recipes.md`
- Authoritative docs: <https://openpackage.dev/docs>

For any flag or behavior not listed, run `opkg <subcommand> -h` first — the local CLI is authoritative for installed-version capabilities.
