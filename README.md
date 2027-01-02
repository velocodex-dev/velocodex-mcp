![Velocodex](https://raw.githubusercontent.com/velocodex-dev/velocodex/main/assets/velocodex-header.svg)

# velocodex-mcp

Native Velocodex documentation server implementing the Model Context
Protocol (MCP) over stdio.

Direct-point tools only: one tool, one job, no arguments, no search. The
tool name is the address of the answer, so an AI client never has to guess
what exists or probe with blind queries.

## Tools

| Tool | Call it when |
|---|---|
| `velocodex_skill` | Writing, fixing, or shipping Velocodex code: the agent skill itself |
| `velocodex_skill_setup` | Installing the skill or this MCP server into an agent |
| `velocodex_examples` | A whole runnable program to copy and run |
| `velocodex_traps` | Code fails or behaves surprisingly: pitfalls and VLE codes |
| `velocodex_setup` | Setting up a machine, editor, MCP client, or project |
| `velocodex_install` | The compiler is missing or outdated |
| `velocodex_tutorial` | Learning or teaching Velocodex step by step |
| `velocodex_syntax` | Writing or fixing code: the exact grammar |
| `velocodex_guide` | How the language behaves |
| `velocodex_package_list` | Adding a package: alias names only, resolved live from `velo-registry/registry.toml` |

The same ten documents are exposed as resources: `velocodex://skill`,
`velocodex://skill_setup`, `velocodex://examples`, `velocodex://traps`,
`velocodex://setup`, `velocodex://install`, `velocodex://tutorial`,
`velocodex://syntax`, `velocodex://guide`, and `velocodex://package_list`.

## Agent skill

This repository also ships a standard agent skill in
[`skills/velocodex/`](skills/velocodex/SKILL.md): `SKILL.md` (inner loop,
write-this-not-that, everyday signatures, packages that already exist,
pitfalls, CLI, install) plus `references/` (language, errors, packages,
traps) and runnable `examples/`. Copy the folder into your agent's skills
directory, for example:

```sh
cp -r skills/velocodex ~/.claude/skills/velocodex
```

Full instructions for the skill and the MCP server together:
[docs/skill-setup.md](docs/skill-setup.md), or call the
`velocodex_skill_setup` tool. The MCP payloads for `velocodex_skill`,
`velocodex_skill_setup`, `velocodex_examples`, and `velocodex_traps` are
generated from those exact files by `tools/gen_skill.velo`
(`velocodex run tools/gen_skill.velo`), so the installed skill and the
served skill can never drift.

Content targets Velocodex 0.4.0 (Alpha): SpaceLaw, the one automatic
memory system on every target (nothing to choose or configure, and you
still write no memory code), `show(x)`, platform header blocks with
`VLE3303`, Float constants and Float `%`, per-project `.velo/cache`,
`add --global`, package types, extension commands, the
`velocodex-vscode-0.4.0.vsix` editor extension, and the one-import
`pkg:velo-ui/ui` window API.

## Build

```powershell
velocodex build src/main.velo -o velocodex-mcp.exe
```

## Run

```powershell
.\velocodex-mcp.exe
```

MCP client configuration example (stdio):

```json
{
  "mcpServers": {
    "velocodex": {
      "command": "path/to/velocodex-mcp.exe"
    }
  }
}
```

## Prebuilt binaries

Download the latest binaries from the
[releases page](https://github.com/velocodex-dev/velocodex-mcp/releases/latest):
Windows x64, Linux x64, and Linux ARM64.

## License

MIT OR Apache-2.0.
