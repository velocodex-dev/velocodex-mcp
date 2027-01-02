# Writing Velocodex

Companion to [../SKILL.md](../SKILL.md). For the exact grammar call the
`velocodex_syntax` MCP tool; for behavior in depth call `velocodex_guide`.
This file is the short, always-available version.

## A file, an entry point, a definition

- No `main`: top-level statements run in order and are the entry point.
- Blocks: indentation plus a colon after the header. No braces, no
  semicolons in ordinary code.
- `dfn name(param: Type) -> Type:` defines a function (dfn = define
  function). A function with no `-> Type` returns `Unit`.
- `let` is immutable, `var` is mutable. Assignment never declares.
- Comments start with `//`.

```velo
dfn greet(name: Str) -> Str:
    return f"hello, {name}"

println(greet("velo"))
```

## Types

`Int` (i64, overflow wraps), `Float` (f64, `%g` formatting), `Bool`,
`Str`, `Ptr`, arrays `[T]`, tuples `(A, B)`, nominal structs, enums with
unit or payload variants. Strict static typing; no user generics in v1.
Structs construct positionally: `Point(3, 4)`, fields read as `p.x`.
Enum values are qualified: `Shape.Circle(2)`.

## Control flow

```velo
for i in 0..<5:
    if i % 2 == 0:
        println(f"{i} even")
    else:
        println(f"{i} odd")

var n = 3
while n > 0:
    n = n - 1

match shape:
    case Shape.Circle(r):
        println(r)
    case _:
        println("other")
```

Patterns support literals, integer ranges (`1..9`, `1..<9`), strings, enum
variants with binders, and the wildcard `_`. `match` can also be an
expression whose case body is one expression. A `match` statement does not
satisfy a function's return type; keep the trailing `return`.

## Strings

- Plain `"..."`, interpolation `f"... {expr} ..."`, multi-line triple-quoted
  strings, escapes `\n \t \" \\ \x41 \u{263A}`.
- Builtins: `len(s)`, `slice(s, from, to)`, `str(x)`, `println(x)`,
  `show(x)` (prints and returns `x`).
- `import "std:str"` for `split`, `join`, `trim`, `upper`, `lower`,
  `contains`, `replace`, `parse_int` returning `(Bool, Int)`,
  `parse_float`, `format_float`, and `StrBuilder`
  (`sb_new` / `sb_append` / `sb_str`) for building text in a loop.

## Modules and packages

- `import "std:str"` — standard library, ships with the compiler.
- `import "pkg:http"` / `import "pkg:http/server" as srv` — packages added
  with `velocodex add`. Exact names: [packages.md](packages.md).
- Relative imports load sibling files. Only `library` packages are
  importable with `pkg:`.

## Memory

SpaceLaw is the one automatic memory system on every target: nothing to
choose or configure, no memory flags, no borrow checker, no collector
pauses, and long-running loops stay flat. Ordinary code manages nothing.
The old `--mem=auto` / `--mem=region` / `--check-mem` options are removed;
`--explain-memory`, `--memory-diagnostic=json`, and `--stats=memory`
report `law=spacelaw` when you need to inspect a decision.
Manual memory is opt-in with `[unlock-memory-partial]`, `@alloc`, `@free`,
mainly for FFI (`extern`, `@dlopen`, `@call_ptr`).

## Concurrency

`std:task` cooperative tasks on one worker, `std:thread` OS threads and
atomics, `std:chan` blocking Int channels with select, `std:sync` Mutex /
WaitGroup / Once / RwLock. wasm32 has no threads; keep browser examples
single-threaded.

## Platform blocks

`[windows_x64]:`, `[linux_x64]:`, `[linux_arm64]:`, `[wasm32]:` — the
matching block compiles, the others are removed before checking. Names
defined only for another platform are `VLE3303`. No block means ordinary
cross-platform code. See [../examples/platform.velo](../examples/platform.velo).

## Velocodex 0.4.0

- Float constants are supported: `pub const SCALE = 4.0`, including
  negative values, references to earlier constants, and constant folding.
- Float `%` is truncated remainder, with the sign following the dividend:
  `5.5 % 2.0` is `1.5` and `-5.5 % 2.0` is `-1.5`.
- Mixed Int/Float arithmetic is still rejected; there is no implicit
  Int-to-Float promotion.
