# CLAUDE.md: `bjq` v1.0.0

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages` and `blood show <symbol>` before you write Blood code.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines
   or less, writes in `edit.blood` only.
3. **Real jq decides.** Run it before you change what a filter prints, and record the case in `parity.blood`.
4. **Doubt is a refusal.** An edit that does not read back as the wanted value is not written.
5. Gate: `blood check && blood lint && blood test` (`30/30`), a release build, `./bjq torture-check --all` (`41/41`), then
   `bsynth scan --repo . --json`. No findings. On macOS and on Linux.
6. [README.md](README.md) and the help text change with the behavior, in the same commit.
