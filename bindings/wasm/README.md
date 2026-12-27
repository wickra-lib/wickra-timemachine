<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/npm.svg)](https://www.npmjs.com/package/wickra-timemachine-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — WASM

---

**Scrub the whole crypto market like a video — for WASM. `npm install wickra-timemachine-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A video player for markets: the page loads one file with an hour of events, and from then
on the slider needs no network. Every frame is computed in the tab.

## Install

```bash
npm install wickra-timemachine-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # no bundler: the page awaits init() before anything else
wasm-pack build --target nodejs   # for node:test / Node.js
```

## Quick start

```js
import { TimeMachine } from "wickra-timemachine-wasm";

const feed = [
  { ts: 10, symbol: "BTC-USDT", feed: { kind: "market", type: "trade",
    symbol: { base: "BTC", quote: "USDT" }, price: "100", quantity: "1",
    aggressor: "Buy", timestamp: 10 } },
  { ts: 20, symbol: "BTC-USDT", feed: { kind: "market", type: "trade",
    symbol: { base: "BTC", quote: "USDT" }, price: "110", quantity: "2",
    aggressor: "Sell", timestamp: 20 } },
].map((l) => JSON.stringify(l)).join("\n");

const tm = new TimeMachine("{}");
tm.command(JSON.stringify({ cmd: "load", data: feed }));
const snapshot = JSON.parse(tm.command(JSON.stringify({ cmd: "seek", ts: 20 })));
console.log(snapshot.symbols["BTC-USDT"].last); // 110
```

Put `seek` on the `input` event of a range slider and draw what comes back; `play` prepares
several frames at once. Both throw if something is missing, and so does the constructor. The
fields are in
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).
`tm.free()` lets go of the recording.

### Determinism

One symbol is folded after the other here, all of them at once on a server. A link to a
moment shows both visitors the same market all the same.

## Benchmark

In a browser it is not measured. On all cores of a PC a recording of 100 000 events takes
about 16.5 ms per jump; `snapshot_interval` keeps the way back short
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://timemachine.wickra.org/api/wasm>
- **A slider over two trades:** [`examples/wasm/scrub.html`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/wasm/scrub.html)
- **Choosing the interval:** [Cookbook.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/Cookbook.md#choose-a-snapshot_interval)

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
