# CLAUDE.md — npm CLI Codebase Guide

This file provides guidance for AI assistants working in the `npm/cli` repository.

## Repository Overview

This is the official **npm CLI** (`npm` v11), the package manager bundled with Node.js. It is a JavaScript/Node.js project with no TypeScript compilation step.

- **Version**: 11.7.0
- **License**: Artistic-2.0
- **Node.js requirement**: `^20.17.0 || >=22.9.0`
- **Entry point**: `bin/npm-cli.js` → `lib/cli.js` → `lib/cli/entry.js`

---

## Project Structure

```
cli/
├── bin/                    # Executable entry points (npm, npx)
├── docs/                   # Documentation source (Markdown)
│   └── lib/content/        # Command and config docs
├── lib/                    # Core npm library
│   ├── cli/                # CLI bootstrap (entry, exit-handler, validate-engines)
│   ├── commands/           # One file per npm command (install.js, publish.js, etc.)
│   ├── utils/              # Shared utilities
│   ├── npm.js              # Central Npm class
│   ├── base-cmd.js         # Base class for all commands
│   ├── arborist-cmd.js     # Base for dependency-tree commands
│   ├── lifecycle-cmd.js    # Base for lifecycle script commands
│   ├── package-url-cmd.js  # Base for URL-opening commands
│   └── cli.js              # CLI entry wrapper
├── workspaces/             # Internal npm packages (published separately)
│   ├── arborist/           # @npmcli/arborist — dependency tree management
│   ├── config/             # @npmcli/config — configuration handling
│   ├── libnpmaccess/       # Access control API
│   ├── libnpmdiff/         # Diff API
│   ├── libnpmexec/         # Exec API
│   ├── libnpmfund/         # Fund API
│   ├── libnpmorg/          # Organization management API
│   ├── libnpmpack/         # Pack API
│   ├── libnpmpublish/      # Publish API
│   ├── libnpmsearch/       # Search API
│   ├── libnpmteam/         # Team management API
│   └── libnpmversion/      # Version bumping API
├── test/                   # Tests mirroring lib/ structure
│   ├── fixtures/           # Shared test helpers (mock-npm.js, mock-registry, etc.)
│   └── lib/                # Unit tests for lib/
├── mock-globals/           # @npmcli/mock-globals workspace
├── mock-registry/          # @npmcli/mock-registry workspace
├── tap-snapshots/          # Tap snapshot files (auto-generated)
├── smoke-tests/            # End-to-end integration tests
└── scripts/                # Build and maintenance scripts
```

---

## Architecture

### CLI Initialization Flow

```
bin/npm-cli.js
  └── lib/cli.js                     # enable compile cache, validate engines
        └── lib/cli/validate-engines.js
              └── lib/cli/entry.js   # create Npm, load config, exec command
```

### The `Npm` Class (`lib/npm.js`)

The central class that:
- Loads configuration via `@npmcli/config`
- Resolves and dispatches commands
- Manages display, logging, and timers
- Exposes `npm.exec(command, args)` to run a command

### Command Architecture

All commands live in `lib/commands/` and follow a class hierarchy:

```
BaseCommand          (lib/base-cmd.js)
├── ArboristCmd      (lib/arborist-cmd.js)   — install, update, dedupe, etc.
├── LifecycleCmd     (lib/lifecycle-cmd.js)  — start, stop, restart, test
├── PackageUrlCmd    (lib/package-url-cmd.js)— bugs, docs, repo
└── (direct)                                 — publish, version, etc.
```

Each command class must define these static properties:
- `static name` — command name (matches filename)
- `static description` — short description
- `static params` — array of config param names shown in `-h` output
- `static usage` — usage strings (optional, defaults to `['']`)

Commands may also define:
- `static workspaces = true` — supports workspace filtering
- `static ignoreImplicitWorkspace` — skip implicit workspace detection
- `static checkDevEngines = true` — check `devEngines` in package.json

### Command Resolution (`lib/utils/cmd-list.js`)

The `deref(c)` function resolves user input to a command name:
1. Exact match in `commands` array
2. Alias lookup in `aliases` map
3. Abbreviation via `abbrev` package (e.g. `inst` → `install`)

---

## Development Workflows

### Setup

```bash
git clone git@github.com:npm/cli.git npm
cd npm
node ./scripts/resetdeps.js    # install dev dependencies correctly
```

### Running npm Commands Locally

```bash
node . <command>               # npm command
node . exec -- <package>       # npx equivalent
```

### Running Tests

```bash
node . run test                # run all root tests
node . run test --workspaces   # run all workspace tests too
node . run test-all            # root + all workspaces
```

### Running a Single Test File

```bash
node_modules/.bin/tap test/lib/commands/install.js
```

### Updating Snapshots

```bash
TAP_SNAPSHOT=1 node . run test
```

### Linting

```bash
node . run lint                # check linting
node . run lintfix             # auto-fix linting issues
node . run lint-all            # lint root + all workspaces
```

### Docs Build

```bash
node . run build -w docs       # build documentation
```

---

## Testing Conventions

- Test framework: **[tap](https://node-tap.org/)** (node-tap v16)
- **100% code coverage is required** — tap will fail if coverage drops
- Tests live in `test/lib/` mirroring `lib/`
- Test environment sets `LC_ALL=sk`
- Tap timeout: 600 seconds

### Test Fixtures (`test/fixtures/`)

- **`mock-npm.js`** — `loadNpmWithRegistry` and related helpers; creates a mock `Npm` instance with a temp prefix and optionally a mock registry
- **`tmock.js`** — module mocking utility
- **`tspawk.js`** — wraps `spawk` to prevent unmocked child process spawns
- **`clean-snapshot.js`** — snapshot cleaning helpers (`cleanCwd`, `cleanTime`, etc.)
- **`mock-logs.js`** — capture `proc-log` output in tests

### Typical Test Pattern

```js
const t = require('tap')
const { loadNpmWithRegistry } = require('../../fixtures/mock-npm')

t.test('description', async t => {
  const { npm, registry } = await loadNpmWithRegistry(t, {
    config: { audit: false },
    prefixDir: {
      'package.json': JSON.stringify({ name: 'my-pkg', version: '1.0.0' }),
    },
  })

  // mock registry responses
  const manifest = registry.manifest({ name: 'abbrev' })
  await registry.package({ manifest })

  await npm.exec('install', ['abbrev'])
  // assertions...
})
```

---

## Code Conventions

### Style

- Plain CommonJS (`require`/`module.exports`) — no ESM
- No TypeScript
- ESLint via `@npmcli/eslint-config`; local overrides in `.eslintrc.local.js`
- Use `node:` prefix for built-in modules (e.g. `require('node:path')`)

### Logging

Use `proc-log` for all logging and output — never `console.log`:

```js
const { log, output } = require('proc-log')
log.verbose('tag', 'message')     // verbose log
log.warn('tag', 'message')        // warning
log.error('tag', 'message')       // error
output.standard('text')           // stdout output
```

### Error Conventions

Attach a `code` property to errors for programmatic handling:

```js
throw Object.assign(new Error('something went wrong'), {
  code: 'EMYERROR',
})
```

Common error codes: `EUSAGE`, `EUNKNOWNCOMMAND`, `EBADDEVENGINES`

### Config Access

Config values are accessed via `this.npm.config.get('option-name')` inside commands. Flat options (merged config) are at `this.npm.flatOptions`.

---

## Commit Message Conventions

Uses [Conventional Commits](https://www.conventionalcommits.org/). All PR titles or commits must have one of these prefixes:

| Type    | When to use                                      | Version bump |
|---------|--------------------------------------------------|--------------|
| `feat`  | New feature                                      | minor        |
| `fix`   | Bug fix                                          | patch        |
| `docs`  | Documentation only                               | patch        |
| `deps`  | Dependency updates (internal team only)          | none         |
| `chore` | Tests, tooling, no impact on published artifact  | none         |

Header max length: **80 characters**.

---

## Workspaces

The repo uses npm workspaces. Each workspace under `workspaces/` is an independent npm package with its own `package.json`, `lib/`, and `test/` directories. They are published separately to the npm registry.

To run tests for a specific workspace:

```bash
node . run test -w workspaces/arborist
```

---

## What NOT to Change

- **Dependency updates** — handled exclusively by the npm team's release process
- **Tooling/automation files** — `.github/*`, `.eslintrc.js`, `.commitlintrc.js`, `.licensee.json`, `release-please-config.json` are managed by `@npmcli/template-oss` and should not be edited manually

---

## Key Dependencies

| Package | Purpose |
|---|---|
| `@npmcli/arborist` | Dependency tree reification (`node_modules` management) |
| `@npmcli/config` | Configuration loading and validation |
| `proc-log` | Structured logging and output (replaces `console`) |
| `pacote` | Package fetching (tarballs, manifests) |
| `@npmcli/redact` | Redacts sensitive info from logs |
| `graceful-fs` | Patched `fs` for cross-platform reliability |
| `semver` | Version comparison and range checking |
| `nock` | HTTP mocking in tests |
| `spawk` | Child process spawn mocking in tests |
| `tap` | Test runner with coverage |
