# Third-party work

## jq

The language, the flags and the messages are those of [jq](https://github.com/jqlang/jq) by Stephen Dolan and the jq
contributors. Two things in this repository come from it:

- `src/prelude.blood` has functions that follow the definitions in jq's `src/builtin.jq`.
- `src/parity.blood` records what jq 1.8.2 and jq 1.7 print for 375 runs.

The machine in `src/machine.blood` follows the design that jq describes: a stack of values with forks to go back to. The code is new.

> jq is copyright (C) 2012 Stephen Dolan
>
> Permission is hereby granted, free of charge, to any person obtaining
> a copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to
> the following conditions:
>
> The above copyright notice and this permission notice shall be
> included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
> EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
> MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
> NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
> LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
> OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
> WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Ideas, no code

- [bq](https://github.com/maria-rcks/bq) by maria-rcks (MIT), read at commit `a4743c5329c6e4e1693021c1f31cbb519606d610`: that
  a jq in Blood can start in well under a millisecond, and that it has to be compared with the real jq, case by case.
- The `bjq` example in [Blood](https://github.com/anomalyco/blood) by Anomaly, on which bq is built. It came first and has the same name.

Both are faster than this tool at some things and do only JSON. `bq` is for Linux.

## Linked at build time

`bsafe` and `btelemetry` (MIT), and the packages `toml`, `yaml` and `regex` that come with Blood.
