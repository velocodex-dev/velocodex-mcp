# Velocodex traps

Surprises that cost agents the most time. Each one is a refusal or a
documented behavior, never a silent guess by the compiler.

## Declarations and returns

- Assignment never declares. `count = 41` with no earlier `var count` is
  `VLE3301` unknown name, with a hint to declare it first.
- A `match` statement does not satisfy a return type, even when every case
  returns. Keep the trailing `return` after the `match`.
- `show(x)` prints and returns `x`, but only for `Str`, `Int`, `Float`,
  `Bool`, and enums. Arrays, structs, tuples, `Unit`, and `Ptr` are
  `VLE4001`. A user definition named `show` shadows the builtin.
- `parse_int` returns `(Bool, Int)`. `(false, 0)` on bad input or
  overflow; `-9223372036854775808` is valid. Ignoring the Bool uses `0`.

## Numbers and text

- Integer overflow wraps (two's complement); it does not panic.
- Float formatting is `%g` with 6 significant digits:
  `println(1e20)` prints `1.0e+20`. Float division by zero is `inf`.
- Build long strings with `StrBuilder` (`sb_new`/`sb_append`/`sb_str`) or
  one f-string, not repeated concatenation in a hot loop.
- `slice(s, from, to)` is byte-based; mind UTF-8 boundaries, or use
  `std:utf8` helpers.

## Platform code

- Platform block names are exact: `windows_x64`, `linux_x64`,
  `linux_arm64`, `wasm32`. `[win64]:` is `VLE2003`, listing valid targets.
- A name defined only inside another platform's block is `VLE3303` on this
  target. Add a fallback block instead of hoping it is skipped.
- Imports inside a non-matching block are removed before resolution, so
  they neither load nor leak names into the target.
- `-> [Int]:` as a return type is not a platform block; the parser tells
  them apart. Do not add spaces to "fix" either form.

## Packages and projects

- A project with `velo.toml` reads dependencies only from its own
  `.velo/cache`. If an import fails there, `velocodex install` (or `add`)
  materializes it; the shared environment is for loose scripts only.
- Several cached versions of a global package are never guessed between:
  `velocodex add --global <name>` picks the active one explicitly.
- Only `library` packages import with `pkg:`. Adding an `app` or
  `extension` as a dependency is refused with directions.
- Importing a package your dependency uses (for example `pkg:velo-gpu/...`
  when only `velo-ui` is declared) is `dependency not declared`; declare
  it yourself or go through the library's own import surface.
- `velo.lock` is generated. Change dependencies with `add` / `update` /
  `remove`, never by editing the lock.

## Tooling

- Switching compiler binaries with a warm incremental cache can serve
  stale units: set `VELOCODEX_NO_CACHE=1` when switching or measuring cold
  builds. The cache only activates for module graphs of 2,000+ lines.
- `velocodex check <file> -t <target>` checks a target without building;
  argument order matters, the file comes before `-t`.
- wasm32 has no threads or tasks with OS backing; browser examples must be
  single-threaded.
- Extension commands are new commands only. They cannot intercept or
  shadow `build`, `run`, or other built-ins.
