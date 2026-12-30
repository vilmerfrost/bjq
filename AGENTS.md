# AGENTS.md: `bjq` v1.2.0

## Rule #1: run `blood guide` first

Before you write Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bjq schema FILE...` combines files and `-` in order. JSON output reports `omitted_keys` beyond 32 fields per object.
- `bjq --schema [FILE] [--json]` uses the same one-pass inference with full JSON type names. It defaults to stdin. Keep the 30-line outline and the original shorthand separate.
- `bjq --schema --compact` samples five keys per object, with array lengths, at most three levels and 20 lines. Keep actual sample names even for maps.
- `bjq --require .a --require '.b[0]'` checks every value. Never compile paths as filters. Missing or null paths all appear on stderr and exit 1. Success is silent.
- `bjq --list-recipes [--json]` lists the same registry used by `bjq --recipe NAME [FILE...]`. Keep MCP environment values out of the result. A pin without an installed version has unknown alignment.
- Preserve earlier runtime errors with `-e` and recipes. Plain filters follow jq's last-input status. Escape terminal controls in diagnostics and keep explicit raw output unchanged.
- `bjq --diff A B [--json]` compares one JSON value per file. Compare arrays by index and object members by key. Exit 0 for equal, 1 for different, 2 for invalid JSON or usage and 3 for a fenced file. Use `--diff -- A B` for literal names.
- `bjq -r '.a.b' FILE` works on JSON, JSONL, TOML and YAML alike. The ending of the name decides; `--toml`, `--yaml` and `--json` overrule it.
- `bjq -i '.a.b = 1' FILE` changes the file. Add `--dry-run` to see the result or `--diff` for two lines of context. Both prevent writes. TOML and YAML keep their comments.
- Use `--raw-output0` for NUL-separated output. Explicit halt codes take priority over `-e`.
- Exit 2 names a wrong flag or file. Exit 3 shows where the filter is wrong, or that a file is off limits; that is final.
  Exit 5 is an error in the data, the filter at run time, or the write.

## Layout

| File in `src/` | Holds |
|---|---|
| `main.blood` | The only `provide { std.sys.Host }` outside tests; dispatch and telemetry |
| `cli.blood` | Flags, help, version |
| `require.blood`, `recipes.blood` | Static path checks, inspection arguments and the six built-in filters |
| `run.blood` | A query from arguments to output, messages, exit status |
| `source.blood`, `document.blood` | Inputs, one value at a time; TOML and YAML to values |
| `access.blood` | The fence; opening files |
| `json.blood`, `number.blood`, `heap.blood` | Reading and writing JSON, numbers, the arena that holds all values |
| `syntax.blood`, `compile.blood`, `machine.blood` | Filter to tree, tree to code, and the machine that runs it |
| `prelude.blood`, `native.blood` | Functions in the language itself, and functions in Blood |
| `pattern.blood`, `format.blood`, `date.blood` | Regular expressions, `@csv` and the like, dates |
| `shape.blood` | Shared inference, `schema` shorthand and `--schema` outline |
| `compare.blood` | Read-only `--diff A B` with an explicit stack and full paths |
| `change.blood` | Changes for an editor, including array alignment |
| `toml_edit.blood`, `yaml_edit.blood` | Those changes applied to the text of a file. Pure |
| `edit.blood` | `-i`: the folder lock, the temporary file, the rename. The only code that writes |
| `diagnostic.blood`, `preview.blood` | Builtin hints and unified diffs |
| `parity.blood`, `torture.blood`, `torture_v*.blood` | 388 recorded jq cases and the torture suite, including agent commands in `torture_v120.blood` |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- **Real jq decides.** The target is jq 1.8.2. A new behavior needs a line in `PARITY` that jq 1.8.2 and 1.7 agree on. Record
  what jq prints, never what you expect. Where bjq differs on purpose, README.md says so.
  Test host-specific output such as `%Y` directly against local jq.
- **A value is a handle, not an owner.** A collection moves everything. Whatever has to live across `freeze`, `reset` or a
  collection must be reachable from the roots of the heap: the stack, `waiting` or `kept`.
- Object indexes belong to one slot block. A fork needs its own index. Keep the 4 MiB collection floor and space to double a live array.
- Compile environment references into shared frozen constants. Keep dynamic index operands outside the optional access.
- Nesting must not cost stack. Walk deep values with a list of open work, as `Mover` and `Writer` do.
- An editor may give up but never guess: `edit.blood` reads each new text again and refuses it when it is not the wanted value.
  `random_edits` in `edit_tests.blood` tries 4,000 random edits for each format. Raise the count after a change there.
- **Only `edit.blood` writes to disk**, through a temporary file in the same folder and a rename under the folder lock.
- An error never quotes a fenced file. Every way to open a file goes through `access.blood`. Refuse Git hooks and multiple
  hard links. Hold the folder lock from before reading the edit target until after the rename.
- Telemetry labels are constants, never a word from outside.
- Use Blood `0.0.28` with `bsafe` and `btelemetry` `0.3.0` pinned by commit. After changing a revision, run `blood pkg update` and review the lockfile.
- Keep strict numeric tokens and exact decimal comparison local to file comparison. Query filters retain jq grammar. Preserve `-i --diff` and `--dry-run --diff` as unified previews.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md and the help text change with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test  # 0 findings, 54/54
blood build --release -o ./bjq && ./bjq torture-check --all       # 57/57
# Linux release build for the 4096 KiB streaming check
blood build --release --opt s --lto full -o ./bjq && ./bjq torture-check --all
bsynth scan --repo . --json                                    # 0 hazards
blint check --repo . --pack blood                              # 0 findings
```

The suite compares the record with jq on `PATH` when available. It skips the bloodtools jq shim. Linux needs `clang` and `lld`.
