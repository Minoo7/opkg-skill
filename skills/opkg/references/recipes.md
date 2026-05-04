# opkg recipes

End-to-end workflows. Adapt to local opkg version (`opkg <cmd> -h`).

## Install a private package (auth path)

First failure mode for a fresh machine pulling a private `<scope>/<name>`:

```bash
opkg login                                   # device-flow auth, stores 'default' profile
opkg install <scope>/<private-pkg>
# multiple identities:
opkg login --profile work
opkg install <scope>/<pkg> --profile work
# one-shot, no profile:
opkg install <scope>/<pkg> --api-key opkg_<token>
```

If `opkg install` fails with auth errors before login, the error message names the missing profile/key. Once `opkg login` runs, future installs against that scope resolve silently.

## Personal global toolbelt

Install someone's skill set into `~` so every project on this machine sees it:

```bash
opkg install gh@vercel-labs/agent-skills --global
opkg install gh@vercel-labs/agent-skills --skills react-best-practices --global
opkg list --scope global
```

Materializes under `~/.claude/skills/...`, `~/.cursor/skills/...`, etc. — every detected platform.

## Install a Claude Code plugin on a non-Claude tool

```bash
opkg install gh@anthropics/claude-plugins-official#<sha-or-tag> --dry-run    # preview first
opkg install gh@anthropics/claude-plugins-official#<sha-or-tag>
opkg list gh@anthropics/claude-plugins-official --files                       # see the fan-out
```

Conversion is automatic. Subset with `--plugins <name>` if the marketplace bundles many. Pin `#<sha-or-tag>` over moving branches; otherwise teammates get drift on each `opkg install`.

## Wrap a non-opkg agent-config repo

User points at a GitHub repo with `.claude-plugin/`, `skills/`, or similar — but no `openpackage.yml`. **Don't run `opkg install gh@<owner>/<repo>` directly** (results vary by opkg version, and you skip the trust check).

Sandbox + inspect + wrap:

```bash
mkdir -p /tmp/wrap-<repo> && cd /tmp/wrap-<repo>
git clone --depth 1 https://github.com/<owner>/<repo>.git src
ls -la src/                                # what shape is it?
# Read each command body / agent / hook / mcp entry. Surface anything that
# auto-runs scripts or expects credentials.

opkg new <scope>/<name> --scope global
opkg add <scope>/<name> src/.claude/skills/  # whatever the repo actually ships
opkg add <scope>/<name> src/.cursor/rules/   # adapt per repo

opkg list <scope>/<name> --files            # verify universal layout
opkg install <scope>/<name> --dry-run       # preview fan-out
opkg install <scope>/<name>                 # apply
```

The wrapped `<scope>/<name>` is what your workspace manifest depends on, not the upstream `gh@…` ref. Bump by re-cloning and re-ingesting.

## Author from existing platform-specific files (one-time migration)

You already have content in `.cursor/rules/typescript/` (or `.claude/skills/foo/`, etc.) you want to share. One-time ingest into a fresh `@minoo`-scoped package:

```bash
opkg new @minoo/typescript --scope global
opkg add @minoo/typescript .cursor/rules/typescript/   # 0.8.x positional form
# newer opkg: opkg add .cursor/rules/typescript/ --to @minoo/typescript --copy

opkg list @minoo/typescript --files                    # verify universal layout
opkg install @minoo/typescript                         # test fan-out
```

opkg converts `.cursor/rules/...` paths into the package's universal `rules/...` layout. From here on, **`@minoo/typescript` is canonical**; the original platform dir is now derived output and should not be edited directly.

## Author greenfield (no source platform)

```bash
opkg new @minoo/<name> --scope global
$EDITOR ~/.openpackage/packages/@minoo/<name>/skills/<name>/SKILL.md
$EDITOR ~/.openpackage/packages/@minoo/<name>/openpackage.yml   # description, keywords, deps
opkg install @minoo/<name>                                       # smoke test
```

## Compose packages — declare deps, don't copy

If `@minoo/nextjs` should bundle the rules from `@minoo/essentials`, add a dependency in the manifest, never `opkg add` the files in:

```yaml
# ~/.openpackage/packages/@minoo/nextjs/openpackage.yml
name: "@minoo/nextjs"
version: 0.1.0
dependencies:
  - name: "@minoo/essentials"
    version: ^1.0.0
```

Then `opkg install @minoo/nextjs` transitively installs `@minoo/essentials` too. Bumps to `essentials` propagate on the next install — nothing to re-vendor.

The same shape works for upstream packages:

```yaml
dependencies:
  - name: gh@vercel-labs/agent-skills
  - name: gh@anthropics/claude-plugins-official
```

## Team-shared project config

Inside a repo:

```bash
cd ~/myproject
opkg install essentials typescript nextjs   # records under .openpackage/openpackage.yml
git add .openpackage/openpackage.yml .openpackage/openpackage.index.yml
git commit -m "chore: add opkg agent config"
```

Teammate clones, then runs the canonical bootstrap — bare `opkg install`, no args:

```bash
opkg install   # reads .openpackage/openpackage.yml, installs every dep
```

## Per-platform variants

When a single package needs different content per platform:

**Frontmatter**:
```yaml
---
description: NextJS UI builder
openpackage:
  opencode: { mode: subagent, tools: { write: true, edit: true, bash: true } }
  claude:   { name: ui-builder, tools: "Read, Edit, Bash, Grep, Glob" }
---
You are a NextJS UI designer …
```

**Filename marker** (only installed for cursor):
```
.openpackage/packages/nextjs/commands/setup.cursor.md
```

Or capture from a platform subdir:
```bash
opkg add <package> .cursor/commands/setup.md --platform-specific
```

## Pin a version, snapshot, and publish

```bash
opkg set @minoo/<name> --ver 1.0.0 --description "…" --keywords ai dx --license MIT
opkg pack @minoo/<name>          # snapshot to ~/.openpackage/registry/@minoo/<name>/1.0.0/
opkg search @minoo/<name> --registry --all
opkg install @minoo/<name>@1.0.0 # exact pin from local registry
```

For remote publish (always under `@minoo`):

```bash
opkg login                                    # device flow, default profile
# fix scope if needed before first publish:
opkg set <name> --name @minoo/<name>
opkg publish @minoo/<name>                    # → openpackage.dev
```

The `default` profile in `~/.openpackage/config.jsonc` declares `defaults.scope: @minoo`, so `@minoo` is the canonical home for every published package on this account. Don't publish unscoped or under a different scope.

For multiple identities: `opkg login --profile work`, then `opkg publish --profile work`.

## Constrain platforms

First-time setup of a fresh repo (platforms not yet auto-detectable):

```bash
opkg install essentials --platforms cursor claude opencode
```

Subsequent installs auto-detect by directory presence.

## Inspect what installed where

```bash
opkg list                              # all packages, all files
opkg list <package> --files
opkg list --platforms claude --files   # only claude outputs
opkg view <package>                    # metadata + file list
```

## Daily editing loop

Canonical: edit the package source, re-fan-out.

```bash
$EDITOR ~/.openpackage/packages/@minoo/<name>/skills/<name>/SKILL.md
opkg install @minoo/<name>     # reapplies into platform dirs
```

`opkg save` is a *deliberate exception*. If you knowingly edited a derived file under `.claude/skills/...` etc., `opkg save @minoo/<name>` pulls the change back into the package source. Use it to recover from accidental in-place edits, not to normalize them.

## Resolve a version conflict

Two deps want different versions of the same transitive package:

```bash
opkg install               # fails / warns about conflict
opkg list --deps           # see who wants what
```

Resolve at the **top-level workspace manifest** (`<cwd>/.openpackage/openpackage.yml`):

```yaml
name: my-workspace
dependencies:
  - name: @minoo/nextjs            # wants @minoo/essentials ^1.0.0
  - name: @other/foo               # wants @minoo/essentials ^2.0.0
  # explicit override at the top level:
  - name: @minoo/essentials
    version: ^2.0.0
```

opkg flattens; the top-level pin wins. Rerun `opkg install` to verify.

## Rollback a bad install

```bash
opkg list <pkg> --files                          # see what was written
opkg uninstall <pkg>                             # canonical removal
git checkout HEAD -- .openpackage/ .mcp.json     # restore tracked state
opkg install                                     # reapply workspace manifest from clean
```

Don't `rm -rf` materialized files manually — opkg's index goes stale and future installs misbehave. If the index itself got corrupt: delete `<cwd>/.openpackage/openpackage.index.yml` and rerun `opkg install` to regenerate.

## Wrap an upstream installer in a `@minoo/<name>` package

Some tools ship a recommended bootstrap script (e.g. `npx ctx7 setup`, `npx <x> install`, an `install.sh`) that handles auth/OAuth/API-key minting *and* writes agent config into `.claude/`, `.cursor/`, `.opencode/`, etc. Don't fight that — let upstream's installer do the parts opkg can't (auth bootstrap), then capture the resulting agent-config files into a `@minoo/<name>` package so the *outputs* are opkg-managed and reproducible everywhere else.

```bash
# 1. Sandbox so you can see exactly what the installer writes.
mkdir -p /tmp/wrap-<upstream> && cd /tmp/wrap-<upstream>

# 2. Run upstream's blessed setup. Expect it to write into .claude/, .cursor/,
#    .opencode/, mcp.json, etc. — capture the diff carefully if it touches global state.
npx <upstream> setup

ls -la                   # see what landed
```

Inspect what it produced. Typically:

- `.claude/skills/`, `.cursor/skills/`, `.opencode/skills/` — fan into the package's universal `skills/`.
- `.claude/commands/`, `.cursor/commands/` — same, into `commands/`.
- An MCP snippet (in `mcp.json`, `.cursor/mcp.json`, or stdout). Capture into the package's `mcp.jsonc`. **Do not bake API keys/tokens into the package** — replace with `${ENV_VAR}` references and document the env var the consumer needs.

Wrap:

```bash
opkg new @minoo/<name> --scope global

# Ingest each platform output produced by the installer.
opkg add @minoo/<name> .claude/skills/
opkg add @minoo/<name> .cursor/rules/        # whatever's there
# ...etc, one opkg add per platform-dir source

# If there's an MCP entry, capture the redacted snippet:
$EDITOR ~/.openpackage/packages/@minoo/<name>/mcp.jsonc

# Pin upstream's version in the manifest so future re-bootstraps stay aligned.
opkg set @minoo/<name> --ver 0.1.0 --description "Wrapper around <upstream> v<x>" \
  --keywords mcp wrapper

# Smoke-test in a fresh workspace.
cd /tmp/sandbox && opkg install @minoo/<name>
opkg list @minoo/<name> --files
```

From here on:

- **Future projects** install via `opkg install @minoo/<name>` (or declare it under `dependencies:`) — no need to re-run upstream's setup, no API keys committed.
- **Auth bootstrap** (if upstream needed it) still happens once per machine. Document this in the package's README — e.g. "set `CTX7_API_KEY` env var; run `npx ctx7 login` once".
- **Updating** = re-run step 2 in a fresh sandbox, diff against the current `@minoo/<name>` source, apply changes, bump the version.

You get upstream's correct bootstrap (auth, edge cases) *and* opkg's reproducibility, fan-out, and dependency model.
