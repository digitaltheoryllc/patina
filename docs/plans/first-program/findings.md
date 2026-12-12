# First Program Plan — Findings

> Part of the [first-program plan](./index.md). Steps cite these IDs. IDs are stable: do not renumber them. Append new findings at the end.

This file records only what the [comptime-reflection findings](../comptime-reflection/findings.md) do not already cover. FP-1 to FP-9 come from the 2026-12-09 baseline; FP-10 to FP-12 were added on 2026-12-11, when the plan's scope grew to the whole compiler. Steps cite comptime-reflection findings by their own IDs (for example `PARSE-2`) and these by `FP-` IDs.

## Baseline (2026-12-09)

Checked against branch `claude/first-program-llvm-compile-9b8bc3` at commit `19496b4`. `cargo test` passed: 154 library tests and 2 binary tests. The following were **executed**, not only read:

- The CLI (`target/debug/patina <file>`) on the Patina probes below. It reported success except where the table says the input was rejected (exit status 1) or panicked (exit status 101).
- A throwaway crate outside the repository that depends on `patina` by path and prints `parse_file(..).root.statements` with `{:#?}`. All AST observations below come from that dump.
- `clang` on a hand-written LLVM IR file.

| Probe | Observed result |
|---|---|
| `fun add(a: i32, b: i32): i32 { return a + b * 2 }` | Every parameter type and the return type are `Identifier("_")` (PARSE-2). The body is a flat `Operation` `[a, +, b, *, 2]` (AST-3). |
| `let x = (1 + 2)` | The value is `Literal::Null` (PARSE-1). |
| `return a + b * 2` | Operand identifiers are `"a "` and `"b "`, with a trailing space (FP-8). In `return a + b` at the end of a line, `b` has no trailing space. |
| `if x { return a + b }` | The condition is `"x "`, and inside the braces `b` is `"b "` (FP-8). |
| `let i1 = 2` then `return i1 + 1` | The `let` is accepted; the `return` is rejected with a parse error at `i1` (FP-9). |
| `let foo bar = 1` | Accepted as one identifier, `"foo bar"` (GRAM-1). |
| `x = 1` | Parsed as an `Operation` `[x, =, 1]`, not an assignment (GRAM-12). |
| `for (let i = 0; i < 3; i += 1) { }` | An empty `For` node (PARSE-4). |
| `struct P { x: i32 }` | Panic: `not yet implemented: Unhandled statement type: struct_stmt` at `src/parser.rs:206` (PARSE-3). |
| `let x = 99999999999999999999` | Panic (exit status 101): `ParseIntError { kind: PosOverflow }` at `src/parser.rs:869` (PARSE-6). |
| `let s = "hi\n"` (backslash-n in source) | Rejected by the grammar, exit status 1 (GRAM-4). |
| Not a Patina probe: `define i32 @main() { %r = add i32 40, 2  ret i32 %r }` compiled with `clang t.ll -o t.exe` | Built; running it exited with status 42 (FP-3). |

## Findings

| ID | Finding | Evidence |
|---|---|---|
| FP-1 | **No way to declare an external function, and no output facility.** `function_stmt` requires a `block` body, and the grammar has no `extern` or foreign-function form. There is no built-in print. A compiled program can therefore report a result only through its exit code until a design adds one of these. | `src/grammar.pest:170–172`; no `extern`/`print` match in `src/grammar.pest` |
| FP-2 | **No program entry point is defined.** `root` accepts any sequence of statements, including top-level `let`, `return`, and bare expressions. Nothing identifies `main`, its required signature, or what top-level non-item statements mean in an executable. | `src/grammar.pest:249`; `src/parser.rs:100–108` |
| FP-3 | **Local LLVM install (this Windows machine).** `C:\Program Files\LLVM` provides clang 22.1.8 (target `x86_64-pc-windows-msvc`), `lld`, `lld-link`, and `ld.lld`. It has no `llvm-config`, `llc`, or `opt`, and no static LLVM component libraries. `lib/` has the C-API import library `LLVM-C.lib`, and `bin/` has `LLVM-C.dll`. Hand-written IR compiles and links with `clang`. Whether Rust LLVM binding crates can build against this install was **not** checked. Visual Studio 18 Community is installed (`vswhere -latest -property installationPath` reports `C:\Program Files\Microsoft Visual Studio\18\Community`). Machine-specific; recheck before relying on it. | `Get-Command` and directory listings, 2026-12-09; probe above |
| FP-4 | **CI has no LLVM.** The only workflow runs on `ubuntu-latest`, installs Rust with `rustfmt` and `clippy`, and runs build, test (debug and release), `fmt --check`, and clippy. It installs no LLVM, clang, or linker, and runs no compiled program. | `.github/workflows/ci.yaml` |
| FP-5 | **`link` on this machine's PATH is not the MSVC linker, and which `link` it is depends on the shell.** PowerShell resolves it to GNU coreutils (`C:\Program Files\coreutils\bin\link.exe`); Git Bash resolves it to its own `/usr/bin/link`. This matters only if a step invokes the MSVC linker by bare name. | `Get-Command link` (PowerShell) and `which -a link` (Git Bash), 2026-12-09 |
| FP-6 | **No language semantics are written down for the subset a first program needs:** integer widths and the type of an unsuffixed literal, overflow and division-by-zero behavior, evaluation order, whether `if` and blocks yield values, how a function without `return` ends, and what `main` returns. The AST stores integer literals as `i64` (AST-4). The type registry defines `i8`–`i64`, `u8`–`u64`, `f32`, `f64`, `bool`, and `string` builtins, but the grammar's only primitive type names are `iN`/`uN`/`fN` (it also has pointer, array, and function type forms), so `bool` in a type position parses as an identifier. `integer_type` accepts any digit string, such as `i7` or `u99999`, and nothing validates the width. | `docs/` has no language reference; `src/analysis/types.rs:110–175`; `src/grammar.pest:116–126, 135` |
| FP-7 | **Docs disagree about a backend.** The status page lists "Planned: LLVM backend" under Code Generation, while the comptime-reflection plan lists a native-code backend as a non-goal of that plan. This plan makes the LLVM backend real work; the docs must say which plan owns it. | `docs/status/current.md:60–62`; `docs/plans/comptime-reflection/index.md:36` |
| FP-8 | **Identifier names in expressions can include trailing whitespace, while `let` names are trimmed.** `ident_normal` (`ident_start ~ ident_char*`) is not atomic, so the implicit whitespace skip inside the repetition can end up in the matched text (GRAM-1). `Let::parse` trims the name, but `binding` conversion, `Parameter::parse`, and the other `ident` conversions take `as_str()` unchanged. Probes produced `"a "`, `"b "`, and `"x "` for operands, an `if` condition, and an assignment target, depending on what follows the identifier. Such names would not match the trimmed declaration during name resolution. | `src/grammar.pest:37`; `src/parser.rs:299` (trim) vs `src/parser.rs:684, 848` (no trim); probes above |
| FP-9 | **Identifiers that look like type names cannot be used as values.** `atom` tries `atomic_type` before `binding`, and `integer_type`/`floating_type` have no token boundary, so `i1`, `u2`, or `f3` in an expression parses as a type and the rest of the input fails. A `let` pattern uses `ident` directly, so `let i1 = 2` is accepted while `return i1 + 1` is rejected. Related to GRAM-2. | `src/grammar.pest:116–117, 135`; probe above |
| FP-10 | **The compiler is single-threaded.** Nothing in `src/` spawns threads or schedules work in parallel, and no parallelism crate is a dependency. The search hits are unrelated: `spawn` matches `hecs` entity creation. The only synchronization is `AnalysisContext`, which wraps its tables in `Arc<Mutex<..>>`, so every access to the symbol table, type registry, and diagnostics is serialized. Nothing reads multiple files. | Search of `src/` for `thread`, `spawn`, `rayon`, and `parallel`, 2026-12-11; `Cargo.toml:14–20`; `src/analysis/context.rs:2, 6–11`; `src/main.rs:7–15` (one input file) |
| FP-11 | **The language has no concurrency constructs.** The grammar has no thread, task, `async`, atomic, or shared-state syntax, and the type registry has no notion of thread-safe or shareable types. A concurrency-safety analysis has nothing to check until a design adds them. The search hits are unrelated: `atomic` matches the grammar rules `atomic_type` and `atomic_value`. | Search of `src/grammar.pest` and `src/analysis/types.rs` for `thread`, `spawn`, `async`, `atomic`, `sync`, and `send`, 2026-12-11 |
| FP-12 | **There is no target or GPU support.** No code selects or describes a target, and nothing mentions aarch64, GPUs, shaders, SPIR-V, or DXIL. The grammar and types have no shader stages, entry-point attributes, address spaces, or GPU resource types. | Search of `src/` and `Cargo.toml` for `target`, `aarch64`, `gpu`, `shader`, `spir`, `dxil`, and `kernel`, 2026-12-11 (the only `target` matches are the pointer target in `src/analysis/types.rs`) |
