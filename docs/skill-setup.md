# Install the Velocodex skill and MCP server

Two complementary pieces, install either or both:

- **The skill** (`skills/velocodex/`): a standard agent skill folder —
  `SKILL.md` plus `references/` and `examples/`. It is always in context
  and teaches the workflow: inner loop, write-this-not-that, everyday
  signatures, packages that already exist, pitfalls, CLI.
- **The MCP server** (`velocodex-mcp`): the same knowledge as direct-point
  tools, one job each, no arguments, no search. Exact and current on
  demand.

## 1. Get the files

From the velocodex-mcp repository (clone it, or download a release archive):

```sh
git clone https://github.com/velocodex-dev/velocodex-mcp
cd velocodex-mcp
```

The skill is the `skills/velocodex/` folder. The MCP server binary is a
release asset (`velocodex-mcp-windows-x64.exe`, `velocodex-mcp-linux-x64`,
`velocodex-mcp-linux-arm64`), or build it yourself:

```sh
velocodex build src/main.velo -o velocodex-mcp
```

## 2. Install the skill into your agent

Copy the whole folder, unchanged, into the skills directory your agent
reads. Examples:

```sh
# Claude Code, personal: available in every project
cp -r skills/velocodex ~/.claude/skills/velocodex

# Claude Code, one project only
cp -r skills/velocodex <project>/.claude/skills/velocodex
```

```powershell
# Windows (PowerShell), Claude Code personal
Copy-Item -Recurse skills\velocodex "$env:USERPROFILE\.claude\skills\velocodex"
```

Other agents that read `SKILL.md` skills use the same folder unchanged:
copy `skills/velocodex/` into their skills directory, or point them at
`skills/velocodex/SKILL.md`. Do not rename the folder or edit the
frontmatter `name: velocodex`; agents trigger the skill from its
description (`.velo` files, `velo.toml`, `pkg:`/`std:` imports, VLE
diagnostics, Velocodex setup). Restart the agent after installing so the
skill is picked up, then ask it to write a `.velo` program and watch it
follow the skill instead of guessing syntax.

Updating: replace the copied folder with the newer `skills/velocodex/`
from the repository. The skill version tracks the language release named
at the top of `SKILL.md` (currently Velocodex 0.4.0 Alpha).

## 3. Configure the MCP server

Point any MCP client at the server over stdio. Generic form:

```json
{
  "mcpServers": {
    "velocodex": {
      "command": "path/to/velocodex-mcp"
    }
  }
}
```

- Claude Code: put that in `.mcp.json` in the project root (shared with
  the team) or add it with `claude mcp add velocodex -- path/to/velocodex-mcp`.
- VS Code: `.vscode/mcp.json` uses the same shape under a `servers` key:
  `{ "servers": { "velocodex": { "command": "path/to/velocodex-mcp" } } }`.
- Cursor and other clients: same `mcpServers` shape in their MCP settings.

Use an absolute path to the binary. On Linux/macOS make it executable
first: `chmod +x velocodex-mcp`. Restart the client, then confirm the tool
list shows exactly these ten direct-point tools:

| Tool | Call it when |
|---|---|
| `velocodex_skill` | You need the skill text itself, exactly as installed |
| `velocodex_skill_setup` | Installing the skill or the MCP server into an agent |
| `velocodex_examples` | You want complete runnable example programs |
| `velocodex_traps` | Code fails or behaves surprisingly: pitfalls and VLE codes |
| `velocodex_setup` | Setting up a machine, editor, MCP client, or project |
| `velocodex_install` | The compiler is missing or outdated |
| `velocodex_tutorial` | Learning or teaching Velocodex step by step |
| `velocodex_syntax` | Writing or fixing code: the exact grammar |
| `velocodex_guide` | How the language behaves |
| `velocodex_package_list` | Adding a package: alias names only, resolved live from `velo-registry/registry.toml` |

The same ten documents are resources: `velocodex://skill`,
`velocodex://skill_setup`, `velocodex://examples`, `velocodex://traps`,
`velocodex://setup`, `velocodex://install`, `velocodex://tutorial`,
`velocodex://syntax`, `velocodex://guide`, `velocodex://package_list`.

## 4. Verify

1. `velocodex --version` prints `velocodex 0.4.0 (Alpha)`. If not, call
   `velocodex_install`.
2. Ask the agent for the Velocodex tool list: ten tools, no search tool.
3. Ask it to write and run `examples/hello.velo` from the skill; it should
   produce `dfn greet(...)` with no `main`, no braces, no semicolons, and
   print `hello, velo`.
