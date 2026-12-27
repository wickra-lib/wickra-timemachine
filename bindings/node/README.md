<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/npm.svg)](https://www.npmjs.com/package/wickra-timemachine)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — Node.js

---

**Scrub the whole crypto market like a video — for Node.js. `npm install wickra-timemachine` — prebuilt native binary, no system dependencies.**

Append every WebSocket message to a file, and this package turns the file back into a
market: the order book at 14:03:27, for all symbols, although nobody saved it then.

## Install

```bash
npm install wickra-timemachine     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

## Quick start

```js
const { TimeMachine } = require("wickra-timemachine");

const symbol = { base: "BTC", quote: "USDT" };
const trade = (ts, price, quantity, aggressor) => JSON.stringify({
  ts, symbol: "BTC-USDT",
  feed: { kind: "market", type: "trade", symbol, price, quantity, aggressor, timestamp: ts },
});
const feed = [trade(10, "100", "1", "Buy"), trade(20, "110", "2", "Sell")].join("\n");

const tm = new TimeMachine("{}"); // the default spec
tm.command(JSON.stringify({ cmd: "load", data: feed }));

const snapshot = JSON.parse(tm.command(JSON.stringify({ cmd: "seek", ts: 15 })));
console.log(snapshot.symbols["BTC-USDT"].last); // 100, the second trade is still to come
```

Prices and quantities are strings, as exchanges send them. `play` with `from`, `to` and
`step` gives a series of snapshots:
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).
Whatever cannot be done throws, in the constructor as in `command`.

### Determinism

`seek` to a moment twice and compare the strings: they are equal, also after a `seek`
somewhere else in between. Tests of your own can therefore pin a whole market.

## Benchmark

100 000 events hold the event loop for about 16.5 ms, a million for 182. A recording of a
whole day is a case for a worker thread
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://timemachine.wickra.org/api/node>
- **Example:** [`examples/node/seek.js`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/node/seek.js)
- **What to write into the file:** [DATASETS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/DATASETS.md#feed)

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
