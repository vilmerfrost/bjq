# `bjq` v1.3.0 Status

- **Release:** `bjq 1.3.0` (`bloodtools v0.7.0` Wave 3 — `F77`, `V04`)
- **Toolchain:** Blood `0.0.28` (100% Pure Blood, 0% Python)
- **Pinned dependencies:**
  - `bsafe 0.4.0` (`5909e486fe6172e4fce9e4db148a1c7afb95220c`, `caps: [.Fs]`)
  - `btelemetry 0.4.0` (`550f76d80d85b262344aac10eccbf5ebeb0be5d8`, `caps: [.Clock, .Env, .Fs]`, `allow_ffi: true`)

## Capabilities Shipped in v1.3.0

1. **Structural JSON Diff (`bjq --diff`):**
   - Semantic JSON comparison ignoring object key ordering while preserving strict decimal numbers and type distinctions (`1` vs `"1"` vs `true` vs `null`).
   - Supports files, `-` for stdin (left or right), and `bsafe.handle.HandleEnvelope` inputs (automatic payload extraction or strict `--handle` validation).
   - Keyed object-array alignment (`--key FIELD`) across reordered arrays with per-field `old`/`new` values and `unchanged_count`; fails closed (exit `5`) on missing, non-scalar, or duplicate keys.
   - Repeatable `--ignore PATH` supporting dotpaths (`.elapsed_ms`, `.items[*].ts`, `..pid`) and JSON Pointers (`/meta/ts`, `/items/*/ts`).
   - Structured summary (`equal`, `added_count`, `removed_count`, `changed_count`, `unchanged_count`, `changes`) with `--json` / `--summary` / `--exit-code`; preserves v1.1.0 plain `--diff A B [--json]` compatibility.
2. **Zero-Temp-File In-Memory MCP / Pipeline Projection (`--project`, `bjq mcp`, `--unwrap-mcp`, `--jsonl-stream`):**
   - Auto-unwraps MCP JSON-RPC `result.content[0].text` (and direct `content[0].text`) JSON in memory with zero temp files.
   - `--unwrap-mcp` composes with any filter, `--require`, `--schema`, `--recipe`, `--diff`, `--project`, and `bjq mcp`.
   - Fails closed (exit `2` on conflicting flags, exit `3` on fenced files, exit `5` on truncated/malformed JSON) with zero secret echo.
   - Preserves `388/388` `jq` parity and universal `--recipe blood-receipt`.

## Verification Gates

- Unit tests: `59/59` (`BLOOD_NO_VERDICT_CACHE=1 blood test`)
- Torture suite: `61/61` (`./bjq torture-check --all`, including `388/388` live `jq` parity and checks `#58`–`#61`)
- Cold execution latency: `< 2 ms` typical (`< 50 ms` torture gate)
- Static checks: `blood check` (`0`), `blood lint` (`0`), `bsynth scan` (`0`), `blint --pack blood` (`0`), `blint --pack docs` (`0`)
