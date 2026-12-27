<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/status.svg)](https://github.com/wickra-lib/wickra-timemachine)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codeql.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/release.svg)](https://github.com/wickra-lib/wickra-timemachine/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/crates.svg)](https://crates.io/crates/wickra-timemachine)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/pypi.svg)](https://pypi.org/project/wickra-timemachine/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/npm.svg)](https://www.npmjs.com/package/wickra-timemachine)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/nuget.svg)](https://www.nuget.org/packages/Wickra.TimeMachine)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-timemachine)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-timemachine-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-timemachine)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/best-practices.svg)](https://www.bestpractices.dev/projects/18836)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/provenance.svg)](https://github.com/wickra-lib/wickra-timemachine/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/docs.svg)](https://timemachine.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/verified.svg)](golden/)

---

**Scrub the whole crypto market like a video — every symbol, full orderbook +
trades + funding, rewound to any moment, reconstructed in O(1) via deterministic
re-fold.**

To seek in your own recording from your own language, start at
**[timemachine.wickra.org](https://timemachine.wickra.org)**. Indicators that can be folded
along are explained at [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).

Wickra Time Machine folds recorded market feeds in the event types of
[`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange), so seeking to any past
timestamp reconstructs the exact microstructure
state by replaying the events themselves — nothing is interpolated, and no
stored state is ever handed back as the answer; the periodic re-fold anchors
only bound how far a backward seek has to replay.

Wickra Time Machine is one data-driven core, `wickra-timemachine-core`: point it at a
recorded universe, `seek(t)`, and it re-folds every symbol's orderbook, tape and
funding state deterministically to that instant. Because the engine is O(1) per
event, seeking scales to the whole market. The core is exposed as a
**JSON-over-C-ABI data API** (`command_json`) in **Rust, Python, Node.js, WASM,
C, C++, C#, Go, Java and R**, plus a reference CLI.

```rust
use wickra_timemachine_core::TimeMachine;

// A timeline over a recorded universe: ten book levels, a bounded tape, and
// any registry indicator folded on each symbol's trade price.
let mut tm = TimeMachine::new(r#"{
    "book_depth": 10,
    "tape_cap": 64,
    "indicators": [{"name": "Rsi", "params": [14]},
                   {"name": "Macd", "params": [12, 26, 9]}],
    "snapshot_interval": 256
}"#)?;

tm.load(&events_jsonl)?;
let snapshot = tm.seek(1_700_000_000)?;   // the whole market at that instant
```

## Status

**0.2.3 — the current release.** Seeking and playing work in all ten languages and in the
command line tool, `cargo install wickra-timemachine`. A web front-end to scrub with is a
later phase.

## Documentation

- [docs/SEEK.md](docs/SEEK.md) — the seek / re-fold pipeline in depth.
- [docs/SNAPSHOTS.md](docs/SNAPSHOTS.md) — the `MarketSnapshot` output shape.
- [docs/DATASETS.md](docs/DATASETS.md) — the recorded-universe wire format.
- [docs/INDICATORS.md](docs/INDICATORS.md) — declaring and folding indicators.
- [docs/DETERMINISM.md](docs/DETERMINISM.md) — why reconstruction is byte-identical.
- [docs/Cookbook.md](docs/Cookbook.md) — task-oriented recipes.
- [ARCHITECTURE.md](ARCHITECTURE.md) — the crates and how they fit together.
- [BENCHMARKS.md](BENCHMARKS.md) — measured throughput and how to reproduce it.
- [THREAT_MODEL.md](THREAT_MODEL.md) — the trust boundary and resource limits.
- [golden/README.md](golden/README.md) — the blessed cross-language corpus.

## How it works

A recorded universe is a JSONL stream of `Record`s: one line per event, each with
a venue timestamp, a symbol key, and a `Feed` payload — a market event (a trade
or an order-book snapshot/delta, re-exported from `wickra-exchange-core`) or a
funding print. A `TimelineSpec` names the book depth, the tape cap, the
indicators to fold on each symbol's trade price, and how often to drop a re-fold
anchor. To `seek(t)`, the core:

1. binary-searches the sorted records for the last event with `ts <= t`;
2. jumps to the nearest anchor at or before that index (bounding backward-seek
   cost to `snapshot_interval`);
3. re-folds the event prefix per symbol — applying book deltas, pushing trades
   onto a bounded tape, advancing the indicator set, tracking funding — fanning
   out across symbols with `rayon`;
4. materialises a `MarketSnapshot`: per symbol, the depth-capped book ladder, the
   recent tape, the footprint, the latest funding, and the indicator values.

`play(from, to, step)` returns one snapshot per step; a `seek(t)` is byte-identical
to the `play` frame that lands on `t`.

## Determinism

Reconstruction is the golden moat: records are held in ordered collections, the
per-symbol maps are `BTreeMap`s, floats are rounded to a fixed grid and non-finite
values collapse to `0.0`, and the snapshot serialises canonically. The same feed +
spec yields a **byte-identical `MarketSnapshot`** on every run, and — because each
binding forwards the command string verbatim — in every language. The
`rayon`-parallel re-fold and the single-threaded (`--no-default-features`, WASM)
path are byte-identical by construction, since each symbol folds independently.

## Quickstart

```bash
# Reconstruct the recorded mini universe at a past timestamp (compact JSON).
wickra-timemachine --dataset golden/data/mini --spec golden/specs/mini.json --seek 1700000600 --format json

# The same seek as a human-readable book ladder, tape and funding per symbol.
wickra-timemachine --dataset golden/data/mini --spec golden/specs/mini.json --seek 1700000600 --format text

# Play a range: one snapshot every step, from an anchor sweep.
wickra-timemachine --dataset golden/data/mini --spec golden/specs/play.json --play 1700000000 1700000700 100 --format json
```

The second command answers:

```text
== snapshot @ 1700000600 ==

[AAA-USDT] last=100.3
  ask          100.6 x 0.9
  -- spread 0.3 --
  bid          100.3 x 0.8
  bid          100.1 x 1
  bid            100 x 2
  Sma(3) = 100.3
  tape (newest 3):
    buy 100.3 x 0.8
    sell 100.2 x 1
    buy 100.4 x 0.5
```

## Use in any language

Load the recording as one string, one record a line, and ask for a moment. In Python, with
`records` as a list of dicts:

```python
import json
from wickra_timemachine import TimeMachine

feed = "\n".join(json.dumps(r) for r in records)  # JSONL of {"ts","symbol","feed"}
tm = TimeMachine("{}")
tm.command(json.dumps({"cmd": "load", "data": feed}))
snap = json.loads(tm.command(json.dumps({"cmd": "seek", "ts": 1700000600})))
print(snap["symbols"]["BTC-USDT"]["last"])
```

Each package has its own page with a recording of two trades to try:
[Python](bindings/python/README.md), [Node.js](bindings/node/README.md),
[WebAssembly](bindings/wasm/README.md), [Go](bindings/go/README.md),
[C#](bindings/csharp/README.md), [Java](bindings/java/README.md),
[R](bindings/r/README.md), [C and C++](bindings/c/README.md). The Rust library is
`wickra-timemachine-core`.

## Project layout

```
crates/timemachine-core   the library: events, spec, per-symbol fold, seek, snapshot
crates/timemachine-cli    the wickra-timemachine CLI
crates/timemachine-bench  criterion micro-benchmarks (snapshots/second)
bindings/*                ten language surfaces (c, python, node, wasm, csharp, go, java, r)
golden/                   feeds + specs + blessed snapshots (the cross-language corpus)
examples/                 one runnable example per language
fuzz/                     libFuzzer targets (spec parse, event fold, seek, command)
```

## Building everything from source

```bash
cargo build --workspace --all-features                 # Rust core + CLI + C ABI
(cd bindings/python && maturin develop --release)      # Python
(cd bindings/node   && npm ci && npm run build)        # Node
(cd bindings/wasm   && wasm-pack build --target web)   # WASM
(cd bindings/csharp && dotnet build)                   # C#
(cd bindings/go     && go build ./...)                 # Go
(cd bindings/java   && mvn -q package)                 # Java
R CMD INSTALL bindings/r                               # R
```

Run `cargo build --release -p wickra-timemachine-c` before the C#, Go, Java and R lines, and
let the loader find what it builds.

## Testing

```bash
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

The bindings seek and play through the recordings of [`golden/`](golden/), five specs of
them, and compare every snapshot with the stored bytes. That none of them lacks a function
another has is checked by `scripts/check_binding_surface.py`.

## Requirements

Nothing below Python 3.9, Node.js 22, Go 1.23, Java 22, .NET 8 or R 4.1 will do for its
binding. The C and C++ examples want a C11 / C++17 compiler and CMake, the workspace Rust
1.87, and the Node.js binding, when built from source, Rust 1.88.

The Time Machine depends on `wickra-core` for the indicator types,
`wickra-exchange` for the event types and `wickra-backtest` for the name ->
indicator registry. All three come from crates.io.

## Benchmarks

A seek folds about six million events a second: 1.6 ms through 10 000 events, 182 ms through
a million, a hundred symbols among them. The table is in [BENCHMARKS.md](BENCHMARKS.md);
reproduce it with `cargo bench -p timemachine-bench`.

## Ecosystem

A recording has to come from somewhere, and a moment is seldom the end of the story:

- [**wickra-exchange**](https://github.com/wickra-lib/wickra-exchange) — the connections
  to ten exchanges; its events are what a record here contains.
- [**wickra-xray**](https://github.com/wickra-lib/wickra-xray) — draws the footprint and
  the liquidity of one symbol over a whole stretch of time.
- [**wickra-impact**](https://github.com/wickra-lib/wickra-impact) — puts an order of
  yours into a recorded book and tells what it would have cost.

The complete list is at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). The Time
Machine reads recorded market data only — no keys, no order placement — and
folds untrusted feeds under explicit depth/tape/anchor bounds.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Time Machine is a research tool, provided "as is" without warranty of any
kind. It reconstructs recorded market microstructure for analysis; nothing here is
financial advice, and trading carries risk of loss.
