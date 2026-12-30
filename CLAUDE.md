# CLAUDE.md: `bjq` v1.3.0

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages` and `blood show <symbol>` before you write Blood code.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines
   or less, writes in `edit.blood` only.
3. **Real jq decides.** Run it before you change what a filter prints, and record the case in `parity.blood`.
   Check host-specific year formatting against local jq. Keep `--diff A B` read-only and independent of `-i --diff FILTER FILE`.
   Compare keys without regard to order and arrays by index. Preserve the 32-field JSON limit for `schema` and `--schema`.
   The outline defaults to stdin and uses full type names. Cap `--schema --compact` at 20 lines, three levels and five keys per object.
   Keep `--require` silent on success and name all missing or null paths on stderr. Preserve earlier failures with `-e` and `--recipe`.
   Keep `--list-recipes` and its JSON form in sync with all six recipes. Never expose MCP environment values.
   Keep `--diff --key`/`--ignore`/`--handle`/`--unwrap-mcp`/`-` read-only and fail-closed on malformed JSON or key errors.
   Keep `--project`, `bjq mcp`, and `--unwrap-mcp` strictly in-memory with zero temporary files.
4. **Doubt is a refusal.** An edit that does not read back as the wanted value is not written.
5. Blood `0.0.28` with `bsafe` and `btelemetry` pinned at `0.4.0`. Run `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (`59/59`),
   a release build (`--opt s --lto full` on Linux), `./bjq torture-check --all` (`61/61`), then
   `bsynth scan --repo . --json`, `blint check --repo . --pack blood`, and `blint check --repo . --pack docs`. No findings. On macOS and on Linux.
6. [README.md](README.md) and the help text change with the behavior, in the same commit.
