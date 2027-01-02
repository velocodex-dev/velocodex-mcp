---
name: velocodex
description: Write, test and ship Velocodex code. Use when a task touches `.velo` files, a `velo.toml` or `velo.lock`, a `pkg:` or `std:` import, a platform header block, a Velocodex diagnostic (VLE code) that needs decoding, or installing/setting up the Velocodex compiler, editor, MCP server, or this skill.
---

# Velocodex

Native systems language with a script feel: indentation blocks, a colon
after every block header, no braces, no semicolons, no `main` function.
100% self-hosting. No C, no LLVM, no other language, no other toolchain.
Current release: **0.4.0 (Alpha)**. Targets: `windows_x64`, `linux_x64`,
`linux_arm64`, `wasm32`.

- **Inner loop:** edit, then `velocodex run <file.velo>` (or `velocodex run`
  inside a project). Compile is milliseconds; do not batch guesses.
- **Finish gate:** `velocodex check` plus a build for every target you ship:
  `velocodex build <file.velo> -t <target> -o <out>`. Cross-check without
  building: `velocodex check <file.velo> -t <target>`.
- **Never guess** syntax, commands, package names, or std signatures. If the
  `velocodex-mcp` server is connected, call its direct-point tools (below).
  Otherwise read [references/language.md](references/language.md).

> **Alpha:** diagnostics are coded (`error[VLE3303]: ...`) and located
> (`file.velo:line`). Read the code, then
> [references/errors.md](references/errors.md). Runtime panics report file
> and line on every backend.

## Write this

| Write | Not |
|---|---|
| `dfn greet(name: Str) -> Str:` (dfn = define function) | `fn greet(...)`, `def greet(...)` |
| top-level statements as the entry point | `dfn main():` boilerplate |
| `let x = 1` immutable, `var x = 1` mutable | `x = 1` to declare (assignment never declares) |
| `if cond:` / `else:` / `while cond:` / `for i in 0..<5:` | braces `{ }`, semicolons `;` |
| `f"hello, {name}"` interpolation | `"hello, " + name` chains, `%` formatting |
| `return show(f"hello, {name}")` print + return | `println(...)` then a second `return` of the same value |
| `let (ok, value) = parse_int(s)` then check `ok` | treating `parse_int` as returning `Int` |
| `import "std:str"`, `import "pkg:http/server" as srv` | guessing module paths or package names |
| `push(xs, 4)`, `len(xs)`, `xs[0]`, `slice(s, 0, 4)` | method calls `xs.push(4)`, `xs.len()` |
| `match shape:` with `case Shape.Circle(r):` | `switch`, fallthrough |
| a `return` after a `match` statement in a value function | assuming exhaustive `match` returns (it does not) |
| `[windows_x64]:` platform block for platform-only code | `#ifdef`, per-platform files the user must import |
| one import `import "pkg:velo-ui/ui"` for windows | importing `window_win` / `window_linux` yourself |
| `velocodex add <name>` inside a project | hand-editing `velo.lock` or copying packages into the tree |
| `velocodex add --global <name>` for a loose script | adding a `velo.toml` just to use one package |

Types are strict and static: `Int` (i64, overflow wraps), `Float` (f64,
`%g` formatting, 6 significant digits), `Bool`, `Str`, `Ptr`, arrays
`[T]`, tuples, nominal structs, enums with payloads. No user generics in
v1. `show(x)` supports `Str`, `Int`, `Float`, `Bool`, and enums; aggregates
are rejected with `VLE4001`. A user definition named `show` wins over the
builtin.

## Everyday signatures

Builtins (no import): `println(x)`, `show(x) -> x`, `len(x) -> Int`,
`push(xs, v)`, `slice(s, from, to) -> Str`, `str(x) -> Str`, `panic(msg)`.

```text
std:str     trim/upper/lower(s)->Str  split(s,sep)->[Str]  join(parts,sep)->Str
            contains/starts_with/ends_with(s,sub)->Bool  replace(s,old,new)->Str
            find(s,sub)->Int  repeat(s,n)->Str  pad_left/pad_right(s,w,fill)->Str
            parse_int(s)->(Bool,Int)  parse_float(s)->Float  format_float(x)->Str
            sb_new()->StrBuilder  sb_append(b,s)  sb_append_byte(b,c)  sb_str(b)->Str
std:fs      read_text(path)->Str  write_text(path,text)  read_bytes(path)->[Int]
            write_bytes(path,data)  exists(path)->Bool  entries(dir)->[Str]
            remove(path)  rename(from,to)->Bool
std:io      read_line()->Str  read_all()->Str  stdout_write(s)->Int
std:json    parse(text)->Json  stringify(v)->Str  obj_get(v,key)->Json
            is_null/is_bool/is_int/is_float/is_str/is_arr/is_obj(v)->Bool
            as_bool/as_int/as_float/as_str(v)  arr_len(v)->Int  arr_at(v,i)->Json
std:process run(cmd)->Int  run_max(cmd,ms)->Int  capture(cmd)->Str
            feed(cmd,input)->Str  exit_now(code)
std:time    now_ms()->Int  now_ns()->Int  sleep_ms(ms)  format_utc(ms)->Str
std:math    sqrt/floor/ceil/fabs(x:Float)->Float  abs/min/max/clamp(Int)
            fmin/fmax/fclamp(Float)  is_nan/is_inf/is_finite(x)->Bool
std:sort    ints(xs:[Int])->[Int]  strs(xs:[Str])->[Str]
std:map     new()->MapStrInt  get(m,key,def)->Int  put(m,key,value)
            has(m,key)->Bool  del(m,key)  size(m)->Int  keys(m)->[Str]
```

Package aliases are never listed from memory: call the
`velocodex_package_list` MCP tool, which resolves alias names live from
`registry.toml` in `velocodex-dev/velo-registry`. Standard library and
package behavior: [references/packages.md](references/packages.md).
Never invent a signature; check first.

## Already exists

Do not hand-roll these. `velocodex add <name>` in a project,
`velocodex add --global <name>` for a loose script, then
`import "pkg:<name>"`. Resolve the exact alias live with
`velocodex_package_list`; behavior is in
[references/packages.md](references/packages.md).

- **Web/API:** `http` (client + `pkg:http/server`), `web`, `auth`/`jwt`,
  `crypto`, `config` (.env/TOML), `log`, `kv`, `sqlite`
- **Data/text:** `csv`, `markdown`, `svg`, `image`, `archive`, `compress`,
  `regex-adv`, `id`/`uuid`, `cli`, `shell`, `watcher`
- **UI/GPU:** `velo-ui` (one window API, `import "pkg:velo-ui/ui"`;
  Windows Direct3D 12, Linux Vulkan, wasm32 browser) and its dependency
  `velo-gpu`. Legacy `gui`/`ui` are not for new work.
- **In std, no add needed:** `std:json`, `std:net`, `std:thread`,
  `std:task`, `std:chan`, `std:sync`, `std:regex`, `std:encoding`,
  `std:hash`, `std:sort`, `std:map`, `std:set`, `std:heap`, `std:deque`.

## A project

```sh
velocodex new app        # or: new <name> --type library|app|extension
cd app
velocodex run            # project mode: no file argument needed
velocodex check
velocodex build
velocodex add http       # dependencies land in ./.velo/cache, pinned in velo.lock
```

`velo.toml` declares `[package] name`, `version`, `type`
(`library` = importable, `app` = runnable and never a dependency,
`extension` = adds a new compiler command), and the compiler requirement
`velocodex = ">=0.4.0"`. A project with `velo.toml` keeps its dependencies
inside its own `.velo/cache`, so copying the project copies its
dependencies; it never silently reads the shared environment. A loose
script with no `velo.toml` resolves `pkg:` from the shared environment:
`velocodex add --global <name>` records one active version, and several
cached versions are never guessed between. `--offline` never touches the
network; `--locked` requires `velo.lock` pins and never rewrites it.
Private repositories: `VELOCODEX_GITHUB_TOKEN` or `GITHUB_TOKEN`.

## Memory

SpaceLaw is the one automatic memory system, on every target. There is
nothing to choose or configure: no memory flags, no borrow checker, no
lifetime annotations, and no collector pauses. Long-running loops and
per-frame work stay flat instead of slowly growing. Ordinary code needs
no memory management at all. The old `--mem=auto` / `--mem=region` /
`--check-mem` options are removed; inspect decisions with
`--explain-memory`, `--memory-diagnostic=json`, or `--stats=memory`
(they report `law=spacelaw`). Manual
memory is opt-in only: `[unlock-memory-partial]` with `@alloc` / `@free`
for FFI and low-level work. Do not add manual frees to ordinary code.

## Platform blocks

Ordinary code cross-compiles as-is. Low-level platform code goes in a
platform header block; the matching block is spliced in place, the others
are removed before imports resolve and before checking:

```velo
[windows_x64]:
    dfn backend_name() -> Str:
        return "Direct3D 12"

[linux_x64]:
    dfn backend_name() -> Str:
        return "Vulkan"

[wasm32]:
    dfn backend_name() -> Str:
        return "browser"
```

Valid names are exactly `windows_x64`, `linux_x64`, `linux_arm64`,
`wasm32` (a typo is `VLE2003`). Blocks work at top level and inside
functions. Referring to a name defined only for another platform is
`VLE3303`. Partial features stay cross-compiling with a fallback block that
prints or returns a placeholder. See
[examples/platform.velo](examples/platform.velo).

## Pitfalls

- Assignment never declares: `count = 41` without `var count` is
  `VLE3301` unknown name.
- A `match` statement does not satisfy a function's return type, even when
  exhaustive; add the trailing `return`.
- `parse_int` returns `(Bool, Int)`; ignoring `ok` silently uses `0`.
- Integer overflow wraps; it does not panic.
- `show(x)` on arrays/structs/tuples is `VLE4001`, not a format guess.
- Only `library` packages can be imported with `pkg:`; an `app` or
  `extension` dependency is refused with directions.
- Extensions add new commands only; they cannot shadow `build`/`run`.
- More traps: [references/traps.md](references/traps.md).

## The CLI

| Question | Command |
|---|---|
| Start / learn | `velocodex new <name> [--type library\|app\|extension]` / `velocodex --version` |
| Inner loop | `velocodex run [<file.velo>] [-- args]` / `velocodex check [<file.velo>] [-t <target>] [--json]` |
| Ship | `velocodex build [<file.velo>] [-t windows_x64\|linux_x64\|linux_arm64\|wasm32] -o <out>` |
| Packages | `velocodex add [--global\|--dev\|--extension] <name>` / `install` / `update [<name>]` / `remove <name>` / `tree` / `outdated` / `search [<query>]` |
| Publish | `velocodex publish [--dry-run] [--registry <dir>]` (local artifact, no network) |
| Tooling | `velocodex fmt -w <file.velo>` / `velocodex doc <file.velo> -o API.md` / `velocodex lsp` / `velocodex clean` |

Flags: `--offline`, `--locked`, `--features <list>`, `--stats=time|memory|alloc`.
`VELOCODEX_NO_CACHE=1` disables the incremental cache (use it when switching
compiler binaries). The cache is per project in `.velo/incremental/` and
only activates for module graphs of 2,000+ lines.

## Install

Linux x64 / Linux ARM64:

```sh
curl -fsSL https://raw.githubusercontent.com/velocodex-dev/velocodex/main/install.sh | sh
```

Windows x64 (PowerShell):

```powershell
irm https://raw.githubusercontent.com/velocodex-dev/velocodex/main/install.ps1 | iex
```

Manual assets (Windows x64, Linux x64, Linux ARM64, VS Code `.vsix`,
`SHA256SUMS.txt`):
https://github.com/velocodex-dev/velocodex/releases/latest

Verify: `velocodex --version` prints `velocodex 0.4.0 (Alpha)`.
VS Code: `code --install-extension velocodex-vscode-0.4.0.vsix`, then pick
the Velocodex Dark or Velocodex Light theme.

## Agent setup: this skill + the MCP server

This folder is a standard agent skill: `SKILL.md` plus `references/` and
`examples/`. Install it where your agent reads skills, for example:

```sh
# Claude Code, personal (all projects)
cp -r skills/velocodex ~/.claude/skills/velocodex
# Claude Code, one project
cp -r skills/velocodex <project>/.claude/skills/velocodex
```

Other agents that read `SKILL.md` skills use the same folder unchanged;
point them at `skills/velocodex/SKILL.md` or copy the folder into their
skills directory. Restart the agent afterwards so the skill is picked up.

The companion MCP server (`velocodex-mcp`, stdio) serves the same knowledge
as direct-point tools, one job each, no arguments, no search. Configure it
in your MCP client:

```json
{
  "mcpServers": {
    "velocodex": {
      "command": "path/to/velocodex-mcp"
    }
  }
}
```

| Tool | Call it when |
|---|---|
| `velocodex_skill` | You need this skill text itself, exactly as installed |
| `velocodex_skill_setup` | Installing this skill or the MCP server into an agent |
| `velocodex_examples` | You want complete runnable example programs |
| `velocodex_traps` | Code fails or behaves surprisingly: pitfalls and VLE codes |
| `velocodex_setup` | Setting up a machine, editor, MCP client, or project |
| `velocodex_install` | The compiler is missing or outdated |
| `velocodex_tutorial` | Learning or teaching Velocodex step by step |
| `velocodex_syntax` | Writing or fixing code: the exact grammar |
| `velocodex_guide` | How the language behaves |
| `velocodex_package_list` | Adding a package: alias names only, resolved live from the registry |

Skill and MCP are complementary: the skill is always in context and teaches
the workflow; the MCP tools are the exact, current reference on demand.

## Where to read next

| Need | Read |
|---|---|
| Language rules in depth | [references/language.md](references/language.md) or `velocodex_guide` |
| Exact grammar before writing code | `velocodex_syntax` |
| A diagnostic code decoded | [references/errors.md](references/errors.md) or `velocodex_traps` |
| Surprises and refusals | [references/traps.md](references/traps.md) or `velocodex_traps` |
| A package alias | `velocodex_package_list` (live registry); behavior in [references/packages.md](references/packages.md) |
| A whole program | [examples/](examples/) or `velocodex_examples` |
| Step-by-step learning | `velocodex_tutorial` |
