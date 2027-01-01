# bjq 1.3.0

`jq` for JSON, JSONL, TOML and YAML that also diffs, projects MCP responses in memory, edits files in place and shows their
shape in a few tokens. Made for coding agents. One binary in pure Blood `0.0.30` for macOS (arm64) and Linux (x86_64).

```sh
bjq -r '.jobs | keys[]' ci.yml                     # the jq language on YAML and TOML too
bjq -c 'select(.level == "error")' log.jsonl       # a stream of any length in 4 MiB
bjq -i '.limits.requests = 200' app.toml           # a safe edit that keeps comments and layout
bjq --schema log.jsonl                             # inspect types and array lengths
bjq --diff before.json after.json --key id --json  # structural diff with keyed array alignment
bjq --project blood-receipt mcp-response.json      # zero-temp-file MCP unwrap and projection
```

- **It prints what jq prints.** 388 recorded runs of jq 1.8.2 and 1.7 are part of the test suite, exit status included.
- **It starts in the time of an empty process**, and reads 10,000 lines about three times as fast as jq.
- **An edit is all or nothing**, and only the lines that have to change do.
- **Secrets are off limits**, for reading and for writing.

## Install

Needs [Blood](https://github.com/anomalyco/blood) `0.0.30` and `clang` (on Linux also `lld`).

```sh
git clone https://github.com/vilmerfrost/bjq && cd bjq
blood build --release -o ./bjq
# For a smaller Linux x86_64 executable, use this build instead.
# blood build --release --opt s --lto full -o ./bjq
./bjq torture-check --all
```

## Query

`bjq [FLAGS] FILTER [FILE...]`, or standard input without a file. Files that end in `.toml`, `.yaml` or `.yml` are read as such,
all else as JSON or JSONL. `--json`, `--toml` and `--yaml` name the format. YAML files with several documents give several values.
Use `-` anywhere in the file list to read standard input at that point. For example, `bjq -s . first.json - last.json`
combines three inputs in order. Output defaults to JSON.

| Flag | Meaning |
|---|---|
| `-r`, `-j`, `-a` | Strings without quotes; also without line ends; ASCII only |
| `--raw-output0` | Raw strings and a NUL after each result, including with `-j`. An embedded NUL in a raw string raises exit 5 |
| `-c`, `--tab`, `--indent N`, `-S` | One line for each result; indentation; sorted keys |
| `-n`, `-s`, `-R` | No input; all inputs in one array; each line is a string |
| `-e` | The last result decides the exit status unless the filter calls `halt` or `halt_error` |
| `--arg`, `--argjson`, `--rawfile`, `--slurpfile` | Variables: `--arg NAME TEXT` becomes `$NAME` |
| `--args`, `--jsonargs` | What follows the filter goes to `$ARGS.positional` |
| `-f FILE` | Read the filter from a file |
| `--unwrap-mcp` | Unwrap MCP JSON-RPC `result.content[0].text` (or `content[0].text`) JSON in memory before querying, requiring, summarizing, running a recipe or diffing |
| `--jsonl-stream` | Stream compact unbuffered JSONL line by line in constant memory |
| `--unbuffered` | Write each result at once |

An unknown flag is an error that names the flag without repeating an attached `=VALUE`. `bjq --help` has the full list.
Use spaces for option values, as in `--indent 2`, `--from-file query.jq` or `schema --max-depth 2`.
The reader checks the format once per file, including when a JSONL stream follows a YAML or TOML file.

The language is that of jq 1.8.2: paths, slices, `?`, `//`, `if`, `try`, `reduce`, `foreach`, `label`, functions, destructuring,
`limit`, `path`, updates with `|=`, regular expressions, `@csv` and the other formats, dates in UTC, `input`, `$ENV`, SQL-style functions
and streaming forms. Numbers keep their digits until you compute with them.

- In `.a.b?` only the second lookup is optional. Use `(.a.b)?` to catch errors across the chain.
- JSON strings and keys require escaped control characters, including in `fromjson`. A slice object needs both `start` and `end`. Extra keys are ignored.
- Nested values of different types make `contains` and `inside` return false. A top-level type mismatch still raises an error.
- Regex `m` lets a dot match a newline. Use `l` for the longest match, with the earliest match winning ties.
  With lookaround or backreferences, longest matching can require several searches.
  In extended mode (`x`, `(?x)` or combined flags such as `(?ix)`), an unescaped `#` starts a comment outside character classes and quoted text.
  `\Q` makes flags, brackets, spaces and `#` literal until the first `\E` or the end of the pattern.
  In a character class, even a quoted `]` is a member. End the quote with `\E` before closing the class.
  Unlike jq, bjq follows PCRE2 here. An empty `\Q\E` or a stray `\E` adds no member, so a following `]` can still be the first literal in the class.
  Use `(?-x)` to turn the mode off or `(?x:...)` to enable it for one group.
- `@base64d` stops at padding. `@tsv` escapes NUL as `\0`. `join` ignores the separator for a single item.
- As in the host jq, `strftime("%Y")` formats year 99 as `0099` on macOS and `99` on Linux.
- The first reference to `$ENV` or `env` in a compiled filter requests one environment snapshot for the run.

### Different from jq

- Not there: modules and `import`, `localtime`, `strflocaltime`, `builtins`, `modulemeta`, `get_search_list`, `gamma` and its
  relatives, the Bessel functions, `drem`, `modf`, `nextafter` and `nexttoward`. Colored output does not exist either.
- Extra: `leaf_paths` and `date`. `--indent 0` prints one line, as in jq 1.7.
- Compile errors exit 3 and point to the source line and column. Unknown functions can include a suggested spelling or valid arities.
  A regular expression that fails at run time exits 5.
- Nesting ends at 10,000 levels in JSON, 128 in YAML and 64 in TOML.
- TOML dates become strings.

## Check required fields

```sh
bloodtools versions --json | bjq --require .hub_version --require .tools
bjq --require '.jobs[0].name' --require '.["build.id"]' jobs.jsonl
```

Put `--require` first. Every input value must have all the named paths. Use `.` for the root,
dot names, JSON-quoted keys or nonnegative array indexes. Paths cannot run filters.
False, zero, empty strings and empty collections pass. Success is silent. Missing or null
fields exit 1 and name every failed path and input number on stderr. Empty input fails all paths.
Use `--toml` or `--yaml` after the path for piped documents.

## Agent recipes

```sh
bjq --list-recipes --json
bjq --recipe mcp-servers config.toml
bloodtools versions --json | bjq --recipe hub-version
bloodtools doctor --json | bjq --recipe pin-status -s bloodtools-pin.json -
```

`--list-recipes` gives one description per line. Add `--json` for an array of names and descriptions.
`--recipe NAME [FILE...]` reads files or stdin and prints one compact JSON result per value.
For recipes, `--json`, `--toml` and `--yaml` override the file extension. Choose only one input format.
Use `-s` to collect multiple inputs into one array. Recipe output escapes terminal controls.

| Recipe | Input and result |
|---|---|
| `mcp-servers` | Lists name, command and string arguments from `mcpServers`, `mcp_servers` or `servers`. Omits environment fields. Arguments are visible, so keep secrets out of them. |
| `timings` | Accepts a seconds map, a `units` or `timings` map, or `modules` rows with `module` and `seconds`. Returns count, total seconds, nearest-rank p95 and all tests slowest first. Empty tables have a null p95. |
| `blood-receipt` | Shows verdict, ok, status, elapsed_ms, coverage, truncated and error_count. Recognizes standard Blood receipts, `bsynth` (`total_hazards`), `blint` (`active_total`/`counts`/`findings`), `blood test` (`passed`/`failed`/`executed`/`refused`), `btest` (`tests_failed`/`tests_errors` or `tests.fail`/`tests.error`, `total_us`) and torture JSON (`all_passed`, `passed`/`total`). Missing fields are null; non-objects exit 5. |
| `viewport-findings` | Counts bview bugs or findings by viewport and severity. With only grouped bugs, counts groups once per listed viewport. |
| `hub-version` | Shows hub_version, tool_count and unhealthy tool names from `bloodtools versions --json`. |
| `pin-status` | Reads a pin, a doctor report or a pair. Compares versions with or without a leading v. A warning means misalignment. With one version and no warning, aligned is null. |

## Compare two JSON values

`bjq --diff A B [--key FIELD] [--ignore PATH]... [--handle] [--unwrap-mcp] [--summary] [--json] [--exit-code]` compares two
JSON values from files, `-` for standard input (at most one side), or `bsafe.handle.HandleEnvelope` handles. Object key order
and whitespace do not matter. Numbers compare by exact decimal value, so `1` equals `1.0` and differs from
`1.00000000000000001`. Types remain distinct (`1`, `"1"`, `true`, `null`). A missing key differs from a key with value `null`.

```text
$ bjq --diff before.json after.json
changed .users[2].role
removed .legacy
added .active

$ bjq --diff before.json after.json --key id --ignore .elapsed_ms --json --exit-code
{"equal":false,"added_count":1,"removed_count":1,"changed_count":1,"unchanged_count":1,"changes":[...]}
```

- **Keyed array diff (`--key FIELD`):** Aligns arrays of objects by `FIELD` regardless of element order, reporting `added`,
  `removed`, per-field `changed` (`old`/`new`), and `unchanged_count`. Non-object arrays still compare by index. Missing,
  non-scalar or duplicate keys fail closed with exit 5.
- **Ignore paths (`--ignore PATH`, repeatable):** Accepts dotpaths (`.elapsed_ms`, `.meta.ts`, `.items[*].ts`, `..pid`),
  keyed selectors (`[id=1].n`, `[id="1"].n`), and JSON Pointers (`/meta/ts`, `/items/*/ts`). Under `--key`, numeric
  indices (`/1/n`, `[1].n`) match positional array indices, `/*` / `[*]` matches all rows, and `[field=val]` matches by key.
- **Handle envelopes (`--handle`):** Valid `bsafe.handle.HandleEnvelope` inputs are automatically extracted to their
  `payload_json`; pass `--handle` to require valid envelopes and reject tampered tags or plain JSON with exit 5.
- **MCP responses (`--unwrap-mcp`):** Unwraps `result.content[0].text` JSON in memory before comparing.
- **Output & exits:** Plain `bjq --diff A B [--json]` prints one path per line (or `[{"kind":...,"path":...}]` with `--json`)
  and exits 0 equal, 1 different, 2 invalid input or usage, 3 fenced file. With any structured flag (`--key`, `--ignore`,
  `--handle`, `--unwrap-mcp`, `--summary`, `--exit-code`), `-` stdin, or handle envelopes, `--json` emits the summary object
  (`equal`, `added_count`, `removed_count`, `changed_count`, `unchanged_count`, `changes`) and malformed/truncated JSON or key
  errors exit 5 without echoing secrets.

Put this bjq extension first. For a unified edit preview, use `-i --diff FILTER FILE` or `--dry-run --diff FILTER FILE`.
The older `--diff . FILE` and dot updates such as `--diff '.x = 2' FILE` still preview edits.
Use `--diff -- A B` to treat both names literally.

## In-memory MCP and pipeline projection

```sh
mcp_call | bjq --project blood-receipt
mcp_call | bjq --project '{id, ok}' --jsonl-stream
mcp_call | bjq mcp --require .ok --require .items
bjq mcp --diff resp-a.json resp-b.json --ignore .elapsed_ms --json
```

`bjq --project EXPR|RECIPE [FILE...]` projects JSON or JSONL directly in memory with **zero temporary files**. It accepts
either a built-in recipe name (such as `blood-receipt`) or any jq filter, automatically enables `--unwrap-mcp`, and writes
compact single-line ASCII-safe JSON. Add `--jsonl-stream` to flush each projected line immediately.

`bjq mcp ...` runs `--project`, `--diff`, `--recipe`, `--require`, `--schema`, `schema` or a filter with `--unwrap-mcp` enabled.
`--unwrap-mcp` also composes directly with any filter, `--require`, `--schema`, `--recipe` or `--diff`. Structured JSON inside
`result.content[0].text` that is truncated or malformed fails closed with exit 5 and never echoes raw input or secrets.
Conflicting flags (such as `--unwrap-mcp` with `--toml`, `--yaml`, `-R` or `-i`) exit 2.

## Edit

`bjq -i FILTER FILE...` runs the filter on each file and replaces the file with the result. `--dry-run` prints the new text instead.
Use `bjq --dry-run --diff '.port = 9090' app.toml` to preview unified hunks with two context lines.
`--diff` implies a dry run even with `-i`. Unchanged files print nothing.

```
$ bjq -i '.port = 9090 | .limits.hosts += ["c.example"]' app.toml
$ cat app.toml
# Service settings
name = "api"            # shown in logs
port = 9090

[limits]
requests = 100          # per minute
hosts = ["a.example", "b.example", "c.example"]
```

In TOML and YAML, `bjq` works out what differs between the old and the new value and changes only that text. In JSON it keeps the
indentation of the file. The new text is read again before it is written. If it does not hold exactly the value you asked for, the
edit is refused and the file stays as it is. A failed comparison identifies the first differing path and, for multiple documents, the document number.

1. The path must pass the fence. A symbolic link is refused; name the file itself.
2. Lock the folder with `flock` before reading and hold it through the rename. If locking fails or takes over ten seconds,
   the edit stops with exit 5. A dry run reads without taking the lock.
3. A new file in the same folder (`.bjq-*.tmp`, `O_EXCL`) with the mode of the original, then `fsync`. The original is opened with `O_NOFOLLOW`.
4. Check identity, size, mode, link count and modification and status times again. Stop on any change. Then rename and `fsync` the folder.

TOML edits preserve the file header even when the last table is deleted. Editing a comment-only file with `.` leaves it intact.

With several files, each is replaced on its own. Ownership by someone else, extended attributes and ACLs are not kept. Another program
that does not take the lock can still write in the instant between the last check and the rename.

## Schema

`bjq --schema [FILE] [--max-depth N] [--json]` reads standard input by default. This bjq extension infers types in
one pass. It combines records across JSONL lines and array elements. The outline shows up to 30 lines, including a
notice when fields are omitted. The default depth is 6. A trailing `...` marks a depth limit.

```text
$ echo '[{"name":"Eve","tags":["red"]},{"name":null,"tags":[],"ok":true}]' | bjq --schema
array[2..2]
  []: object
    name: string | null
    tags: array[0..1]
      []: string
    ok?: boolean
```

`array[min..max]` gives the shortest and longest lengths. `[]` introduces the element type.
For a map with many similar entries, `<key>` describes their common shape. `--json` returns the input count
in `values` and the inferred tree in `schema`. Array nodes have `len` and, for observed elements, `items`.
Map nodes have `values`. A union uses a list of type names.

`bjq --schema --compact [FILE]` shows at most 20 lines, three levels deep, with array length
ranges, object key counts and up to five sample keys per object. Use `--max-depth` to show fewer levels.
Choose `--json` instead of `--compact` for the machine-readable tree.

### Single-line shorthand

`bjq schema FILE... [--max-depth N] [--json]` folds all values from all files into one shape. Use `-` for standard input.
Text output targets 150 tokens and drops the deepest levels first.

```
$ bjq schema log.jsonl
{level: str, ms: int, msg?: str} (values=3)
$ bjq schema ci.yml
{on: [str (len=1)], jobs: {test: {runs-on: str, steps: [{uses?: str, run?: str} (len=2)]}}}
```

`?` marks a key that some objects lack. With `--json`, `keys` gives the total. Each expanded object lists up to 32 fields
in first-seen order and reports any additional count in `omitted_keys`. The optional list covers the fields shown.

## Exit status

| Exit | Meaning |
|---|---|
| 0 | Success, including explicit `halt` or `halt_error(0)` with `-e` |
| 1 | Missing or null required path, a difference, a failed torture check or a last result of false or null with `-e` |
| 2 | Bad usage, unknown recipe, an unreadable file or invalid JSON in a file comparison |
| 3 | The filter does not compile, or the file is off limits: a secret, or a symbolic link with `-i` |
| 4 | No result with `-e`, or no input for an unslurped recipe |
| 5 | An error while the filter ran, malformed input, or an edit that was refused or failed |
| 141 | A downstream reader closed the pipe |

With `-e` and recipes, a later success cannot clear an earlier runtime error. Ordinary filters
report each error on stderr and use the last input's status as jq does. Explicit halt codes still win.

## Safety

Every path is held against the fence of [bsafe](https://github.com/vilmerfrost/bsafe), as written and as it resolves. Environment
files, private keys, credential files, Git hooks under `.git/hooks` and regular files with multiple hard links are refused with
exit 3. This also applies to `schema`, `--schema`, `--require`, `--recipe`, `--project`, `mcp`, `-i`, `--dry-run`, `--diff`, `-f`, `--rawfile` and `--slurpfile`. Refusals omit the path.
This keeps an agent from an accident. Text that comes in through standard input is not checked.

## Speed

The following measurements are from the initial release. Run `bjq torture-check --all` for current local figures.

| | macOS arm64 | | Linux x86_64 | |
|---|---|---|---|---|
| | bjq | jq 1.8.2 | bjq | jq 1.7 |
| One field of a small file | 1.4 ms | 2.2 ms | 1.0 ms | 2.6 ms |
| One field of 10,000 lines (1.2 MB) | 3.6 ms | 13.9 ms | 7.1 ms | 19.7 ms |
| Peak memory, small file | 3.0 MiB | 3.0 MiB | 3.7 MiB | 3.8 MiB |
| Peak memory, 200,000 lines | 3.1 MiB | | 3.9 MiB | |

The machines are an Apple M5 and an 8-core server. Process start is most of the first line: on a busy Mac it grew to 3.5 ms, and
jq's to 4.7 ms. Memory grows with the largest single value, not with the length of the stream.
For streaming reductions, collection starts at 4 MiB of heap and scales with live data. The suite measures both a filter
and a constant-size `reduce inputs` accumulator over 200,000 records.

## Telemetry

Each call appends one line to a local file through [btelemetry](https://github.com/vilmerfrost/btelemetry): the kind of command, folder
name, time, memory, bytes printed, an estimate of the tokens and the exit status. Never filters, paths or text. Nothing leaves the
machine. Either `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1` turns it off.

## Verify

`blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (59 tests), then `./bjq torture-check --all` (61 checks). See [AGENTS.md](AGENTS.md).
The suite skips the bloodtools `jq` shim when looking for a reference jq on `PATH`.

## Credits

The language is the work of [jq](https://github.com/jqlang/jq) and its contributors. The idea of a jq in Blood comes from the `bjq` in
Anomaly's [Blood](https://github.com/anomalyco/blood) and from [bq](https://github.com/maria-rcks/bq) by maria-rcks, which is faster still
for plain JSON on Linux. No code was taken from those two. See [THIRD-PARTY.md](THIRD-PARTY.md).

MIT. See [LICENSE](LICENSE).
