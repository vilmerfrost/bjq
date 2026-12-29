# bjq

`jq` for JSON, JSONL, TOML and YAML that also edits files in place and shows their shape in a few tokens. Made for coding
agents. One binary in pure Blood `0.0.26`; no Python. macOS (arm64) and Linux (x86_64).

```sh
bjq -r '.jobs | keys[]' ci.yml                     # the jq language on YAML and TOML too
bjq -c 'select(.level == "error")' log.jsonl       # a stream of any length in 4 MiB
bjq -i '.limits.requests = 200' app.toml           # a safe edit that keeps comments and layout
bjq schema log.jsonl                               # what is in there, before you ask for it
```

- **It prints what jq prints.** 330 recorded runs of jq 1.8.2 and 1.7 are part of the test suite, exit status included.
- **It starts in the time of an empty process**, and reads 10,000 lines about three times as fast as jq.
- **An edit is all or nothing**, and only the lines that have to change do.
- **Secrets are off limits**, for reading and for writing.

## Install

Needs [Blood](https://github.com/anomalyco/blood) `0.0.26` and `clang` (on Linux also `lld`).

```sh
git clone https://github.com/vilmerfrost/bjq && cd bjq
blood build --release -o ./bjq
./bjq torture-check --all
```

## Query

`bjq [FLAGS] FILTER [FILE...]`, or standard input without a file. Files that end in `.toml`, `.yaml` or `.yml` are read as such,
all else as JSON or JSONL. `--json`, `--toml` and `--yaml` name the format. YAML files with several documents give several values.
Output is always JSON.

| Flag | Meaning |
|---|---|
| `-r`, `-j`, `-a` | Strings without quotes; also without line ends; ASCII only |
| `-c`, `--tab`, `--indent N`, `-S` | One line for each result; indentation; sorted keys |
| `-n`, `-s`, `-R` | No input; all inputs in one array; each line is a string |
| `-e` | The last result decides the exit status |
| `--arg`, `--argjson`, `--rawfile`, `--slurpfile` | Variables: `--arg NAME TEXT` becomes `$NAME` |
| `--args`, `--jsonargs` | What follows the filter goes to `$ARGS.positional` |
| `-f FILE` | Read the filter from a file |
| `--unbuffered` | Write each result at once |

An unknown flag is an error that names the flag without repeating an attached `=VALUE`. `bjq --help` has the full list.
The reader checks the format once per file, including when a JSONL stream follows a YAML or TOML file.

The language is that of jq 1.8.2: paths, slices, `?`, `//`, `if`, `try`, `reduce`, `foreach`, `label`, functions, destructuring,
`limit`, `path`, updates with `|=`, regular expressions, `@csv` and the other formats, dates in UTC, `input`, `$ENV`, SQL-style functions
and streaming forms. Numbers keep their digits until you compute with them.

### Different from jq

- Not there: modules and `import`, `localtime`, `strflocaltime`, `builtins`, `modulemeta`, `get_search_list`, `gamma` and its
  relatives, the Bessel functions, `drem`, `modf`, `nextafter` and `nexttoward`. Colored output does not exist either.
- Extra: `leaf_paths` and `date`. `--indent 0` prints one line, as in jq 1.7.
- Messages about a wrong filter or regular expression have other words. Exit status 3 is the same.
- Nesting ends at 10,000 levels in JSON, 128 in YAML and 64 in TOML.
- TOML dates become strings.

## Edit

`bjq -i FILTER FILE...` runs the filter on each file and replaces the file with the result. `--dry-run` prints the new text instead.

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
edit is refused and the file stays as it is.

1. The path must pass the fence. A symbolic link is refused; name the file itself.
2. Lock the folder with `flock` before reading and hold it through the rename. If locking fails or takes over ten seconds,
   the edit stops with exit 5. A dry run reads without taking the lock.
3. A new file in the same folder (`.bjq-*.tmp`, `O_EXCL`) with the mode of the original, then `fsync`. The original is opened with `O_NOFOLLOW`.
4. Check identity, size, mode, link count and modification and status times again. Stop on any change. Then rename and `fsync` the folder.

TOML edits preserve the file header even when the last table is deleted. Editing a comment-only file with `.` leaves it intact.

With several files, each is replaced on its own. Ownership by someone else, extended attributes and ACLs are not kept. Another program
that does not take the lock can still write in the instant between the last check and the rename.

## Schema

`bjq schema FILE|- [--max-depth N] [--json]` folds every value into one shape and prints it in under 150 tokens. Large shapes lose
their deepest levels first.

```
$ bjq schema log.jsonl
{level: str, ms: int, msg?: str} (values=3)
$ bjq schema ci.yml
{on: [str (len=1)], jobs: {test: {runs-on: str, steps: [{uses?: str, run?: str} (len=2)]}}}
```

`?` marks a key that some objects lack. `--json` gives the same as data.

## Exit status

| Exit | Meaning |
|---|---|
| 0 | Done |
| 1, 4 | With `-e`: the last result was false or null; there was no result. `torture-check`: 1 when a check failed |
| 2 | Bad usage, or a file that cannot be read |
| 3 | The filter does not compile, or the file is off limits: a secret, or a symbolic link with `-i` |
| 5 | An error while the filter ran, malformed input, or an edit that was refused or failed |

## Safety

Every path is held against the fence of [bsafe](https://github.com/vilmerfrost/bsafe), as written and as it resolves. Environment
files, private keys, credential files, Git hooks under `.git/hooks` and regular files with multiple hard links are refused with
exit 3. This also applies to `schema`, `-i`, `--dry-run`, `-f`, `--rawfile` and `--slurpfile`. Refusals omit the path.
This keeps an agent from an accident. Text that comes in through standard input is not checked.

## Speed

Median of cold processes, start and exit included, as `bjq torture-check --all` prints it.

| | macOS arm64 | | Linux x86_64 | |
|---|---|---|---|---|
| | bjq | jq 1.8.2 | bjq | jq 1.7 |
| One field of a small file | 1.4 ms | 2.2 ms | 1.0 ms | 2.6 ms |
| One field of 10,000 lines (1.2 MB) | 3.6 ms | 13.9 ms | 7.1 ms | 19.7 ms |
| Peak memory, small file | 3.0 MiB | 3.0 MiB | 3.7 MiB | 3.8 MiB |
| Peak memory, 200,000 lines | 3.1 MiB | | 3.9 MiB | |

The machines are an Apple M5 and an 8-core server. Process start is most of the first line: on a busy Mac it grew to 3.5 ms, and
jq's to 4.7 ms. Memory grows with the largest single value, not with the length of the stream.

## Telemetry

Each call appends one line to a local file through [btelemetry](https://github.com/vilmerfrost/btelemetry): the kind of command, folder
name, time, memory, bytes printed, an estimate of the tokens and the exit status. Never filters, paths or text. Nothing leaves the
machine. Either `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1` turns it off.

## Verify

`blood check && blood lint && blood test` (32 tests), then `./bjq torture-check --all` (41 checks). See [AGENTS.md](AGENTS.md).

## Credits

The language is the work of [jq](https://github.com/jqlang/jq) and its contributors. The idea of a jq in Blood comes from the `bjq` in
Anomaly's [Blood](https://github.com/anomalyco/blood) and from [bq](https://github.com/maria-rcks/bq) by maria-rcks, which is faster still
for plain JSON on Linux. No code was taken from those two. See [THIRD-PARTY.md](THIRD-PARTY.md).

MIT. See [LICENSE](LICENSE).
