# Velocodex diagnostics

Diagnostics are located and coded: `file.velo:line: error[VLE3303]: ...`.
The first error wins. Fix it, then re-run `velocodex check`; do not guess
past a coded error. The codes below are the ones agents hit most; the
message text always names the exact problem and, where relevant, the fix.

| Code | Meaning | Usual fix |
|---|---|---|
| `VLE2001` | Parse error: unexpected token, e.g. a missing `)` or a brace where indentation belongs | Read the line; Velocodex has no `{}` or `;` in ordinary code |
| `VLE2003` | Unknown platform block name | Use exactly `windows_x64`, `linux_x64`, `linux_arm64`, or `wasm32` |
| `VLE3301` | Unknown name | Declare it first (`var x = ...`); assignment alone never declares. Or import the module that defines it |
| `VLE3303` | Name defined only for another platform | Add a block for this target, or a fallback block, or guard the call |
| `VLE4001` | Type mismatch | Match the declared type; remember `parse_int` returns `(Bool, Int)`, a `match` statement does not return, and `show(x)` rejects aggregates |

## Reading a failure

1. Note the file, line, and code. The line is where checking stopped, which
   is usually where the mistake is.
2. `velocodex check <file.velo> --json` gives machine-readable diagnostics
   for tooling.
3. Cross-platform failures: check the exact target with
   `velocodex check <file.velo> -t <target>` instead of rebuilding.
4. Runtime panics print `panic: <message> at file.velo:line` on every
   backend and exit non-zero; the location is real, start there.

## Package errors

- `unknown package "<name>"` — the name is not in the registry. Call
  `velocodex_package_list`; never invent a name.
- `dependency not declared` — the import names a package the project did
  not add. `velocodex add <name>`, or rely on the importing library to
  bring its own dependency (for example `velo-ui` brings `velo-gpu`).
- Version conflict errors name both requesters; resolve by aligning the
  requested refs, not by editing `velo.lock` by hand.
- A compiler-requirement error means the package needs a newer Velocodex
  than is installed; call `velocodex_install`.
