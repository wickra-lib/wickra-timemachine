<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — R

---

**Scrub the whole crypto market like a video — for R. `install.packages("wickratimemachine", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Sample a market on your own clock: from a stream of trades and book updates that arrive when
they like, take the state of every symbol each minute, and have a regular series to model.

## Install

```r
install.packages("wickratimemachine", repos = "https://wickra-lib.r-universe.dev")
```

It works from R 4.1 on. A C compiler is used once during the installation, on Windows that of
Rtools, and the replay engine is downloaded with it.

### Building from this repository (contributors)

```bash
cargo build -p wickra-timemachine-c --release
export WKTIMEMACHINE_INC="$PWD/bindings/c/include"   # together they replace the download
export WKTIMEMACHINE_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R     # that folder on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickratimemachine)

# The feed is a JSONL string embedded in the load command; records are joined
# by an escaped newline (\n) inside the JSON string literal.
load_cmd <- paste0(
  '{"cmd":"load","data":"',
  '{\\"ts\\":10,\\"symbol\\":\\"BTC-USDT\\",\\"feed\\":{\\"kind\\":\\"market\\",\\"type\\":\\"trade\\",',
  '\\"symbol\\":{\\"base\\":\\"BTC\\",\\"quote\\":\\"USDT\\"},\\"price\\":\\"100\\",\\"quantity\\":\\"1\\",',
  '\\"aggressor\\":\\"Buy\\",\\"timestamp\\":10}}\\n',
  '{\\"ts\\":20,\\"symbol\\":\\"BTC-USDT\\",\\"feed\\":{\\"kind\\":\\"market\\",\\"type\\":\\"trade\\",',
  '\\"symbol\\":{\\"base\\":\\"BTC\\",\\"quote\\":\\"USDT\\"},\\"price\\":\\"110\\",\\"quantity\\":\\"2\\",',
  '\\"aggressor\\":\\"Sell\\",\\"timestamp\\":20}}',
  '"}'
)

tm <- wktimemachine_new("{}")
invisible(wktimemachine_command(tm, load_cmd))
snapshot <- wktimemachine_command(tm, '{"cmd":"seek","ts":20}')
cat(snapshot) # the market snapshot reconstructed at ts=20
```

### Surface

A recording from a file needs no escaping by hand:
`jsonlite::toJSON(list(cmd = "load", data = paste(readLines(f), collapse = "\n")), auto_unbox = TRUE)`.
For the regular series use `play`, described with the others in
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).
A bad spec is an R error, a bad command a string with `"ok":false`.

### Determinism

`play` over a range equals a `seek` to each of its steps. A series sampled today and one
sampled from the same recording in a year have no digit that differs.

## Benchmark

The core folds 5.5 to 6.1 million events a second, for ten symbols as for a hundred
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://timemachine.wickra.org/api/r>
- **Example:** [`examples/r/seek.R`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/r/seek.R)
- **Fields of a snapshot:** [SNAPSHOTS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SNAPSHOTS.md#shape)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-timemachine/blob/main/SECURITY.md>.

## Disclaimer

Wickra Time Machine is a research tool, provided "as is" without warranty of any
kind. It reconstructs recorded market microstructure for analysis; nothing here is
financial advice, and trading carries risk of loss.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-timemachine/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-timemachine/blob/main/LICENSE-MIT) at your option.
