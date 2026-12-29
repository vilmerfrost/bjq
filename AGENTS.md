# AGENTS.md: `bjq` v1.0.0

## Rule #1: run `blood guide` first

Before you write Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bjq schema FILE` first. It shows the shape of a file of any size in under 150 tokens. Then write the filter.
- `bjq -r '.a.b' FILE` works on JSON, JSONL, TOML and YAML alike. The ending of the name decides; `--toml`, `--yaml` and `--json` overrule it.
- `bjq -i '.a.b = 1' FILE` changes the file. Add `--dry-run` to see the result first. TOML and YAML keep their comments.
- Exit 2 names a wrong flag or file. Exit 3 shows where the filter is wrong, or that a file is off limits; that is final.
  Exit 5 is an error in the data, the filter at run time, or the write.

## Layout

| File in `src/` | Holds |
|---|---|
| `main.blood` | The only `provide { std.sys.Host }` outside tests; dispatch and telemetry |
| `cli.blood` | Flags, help, version |
| `run.blood` | A query from arguments to output, messages, exit status |
| `source.blood`, `document.blood` | Inputs, one value at a time; TOML and YAML to values |
| `access.blood` | The fence; opening files |
| `json.blood`, `number.blood`, `heap.blood` | Reading and writing JSON, numbers, the arena that holds all values |
| `syntax.blood`, `compile.blood`, `machine.blood` | Filter to tree, tree to code, and the machine that runs it |
| `prelude.blood`, `native.blood` | Functions in the language itself, and functions in Blood |
| `pattern.blood`, `format.blood`, `date.blood` | Regular expressions, `@csv` and the like, dates |
| `shape.blood` | `bjq schema` |
| `change.blood` | What differs between two values |
| `toml_edit.blood`, `yaml_edit.blood` | Those changes applied to the text of a file. Pure |
| `edit.blood` | `-i`: the folder lock, the temporary file, the rename. The only code that writes |
| `parity.blood`, `torture.blood` | Recorded output of real jq; the torture suite |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- **Real jq decides.** The target is jq 1.8.2. A new behavior needs a line in `PARITY` that jq 1.8.2 and 1.7 agree on. Record
  what jq prints, never what you expect. Where bjq differs on purpose, README.md says so.
- **A value is a handle, not an owner.** A collection moves everything. Whatever has to live across `freeze`, `reset` or a
  collection must be reachable from the roots of the heap: the stack, `waiting` or `kept`.
- Nesting must not cost stack. Walk deep values with a list of open work, as `Mover` and `Writer` do.
- An editor may give up but never guess: `edit.blood` reads each new text again and refuses it when it is not the wanted value.
  `random_edits` in `edit_tests.blood` tries 4,000 random edits for each format. Raise the count after a change there.
- **Only `edit.blood` writes to disk**, through a temporary file in the same folder and a rename under the folder lock.
- An error never quotes a fenced file. Every way to open a file goes through `access.blood`. Refuse Git hooks and multiple
  hard links. Hold the folder lock from before reading the edit target until after the rename.
- Telemetry labels are constants, never a word from outside.
- `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock`.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md and the help text change with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && blood test                        # 0 findings, 32/32
blood build --release -o ./bjq && ./bjq torture-check --all    # 41/41
bsynth scan --repo . --json                                    # 0 hazards
```

With `jq` on the `PATH`, the suite also compares it with the record. Linux needs `clang` and `lld`.
