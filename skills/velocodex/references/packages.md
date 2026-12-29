# Velocodex packages

Package aliases are resolved live, never copied into this skill. Call the
`velocodex_package_list` MCP tool: it fetches `registry.toml` from
`velocodex-dev/velo-registry` on every call and returns alias names only.
If the tool is unavailable, read that registry file directly. Never invent
a package name from memory.

Install an alias inside a project with `velocodex add <alias>`, or for a
loose script with `velocodex add --global <alias>`. The alias is the
dependency name, so the import is `import "pkg:<alias>"` unless the
package documents a subpath. Any GitHub repository can also be added
directly:

```sh
velocodex add github:owner/repo[@ref]
velocodex add local:../shared shared
```

## How packages behave

- A project with `velo.toml` materializes dependencies into its own
  `.velo/cache`, pinned with SHA and sha256 in `velo.lock`. Copying the
  project copies its dependencies; it never silently reads the shared
  environment.
- A loose script with no `velo.toml` resolves `pkg:` imports from the
  shared environment: `velocodex add --global <name>` records one active
  version. Several cached versions are never guessed between.
- `--offline` never touches the network. `--locked` requires `velo.lock`
  pins and never rewrites the lock.
- `velocodex update [<name>]` moves pins forward, `velocodex tree` shows
  the graph, `velocodex outdated` compares pins with the registry head,
  `velocodex search [<query>]` lists registry packages.
- `[package] type` is `library` (importable), `app` (runnable, never a
  dependency), or `extension` (adds a new compiler command, declared in
  `[extensions]`, `execution = "native"` or `"inmemory-aot"`; extensions
  cannot shadow built-in commands).
- Dev-dependencies, features with optional dependencies, and workspace
  members are supported; dev-dependencies do not propagate to consumers.
- Private repositories: set `VELOCODEX_GITHUB_TOKEN` or `GITHUB_TOKEN`.
  The token is never logged or stored.

## Standard library

Ships with the compiler, no add needed. Import as `std:<name>`:
`binary`, `bridge`, `chan`, `deque`, `encoding`, `fs`, `hash`, `heap`,
`io`, `json`, `map`, `math`, `net`, `os`, `path`, `process`, `rand`,
`regex`, `set`, `sort`, `str`, `sync`, `sys`, `task`, `test`, `thread`,
`time`, `utf8`. Everyday signatures are in [../SKILL.md](../SKILL.md).
