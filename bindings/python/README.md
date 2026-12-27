<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/pypi.svg)](https://pypi.org/project/wickra-timemachine/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — Python

---

**Scrub the whole crypto market like a video — for Python. `pip install wickra-timemachine` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

What did the book of every symbol look like one second before the liquidations started? In
a notebook that is one `seek`, and the seconds after it are a loop.

## Install

```bash
pip install wickra-timemachine     # CPython 3.9 or newer, no dependencies
```

## Quick start

```python
import json
from wickra_timemachine import TimeMachine

feed = "\n".join(json.dumps(line) for line in [
    {"ts": 10, "symbol": "BTC-USDT", "feed": {"kind": "market", "type": "trade",
     "symbol": {"base": "BTC", "quote": "USDT"}, "price": "100", "quantity": "1",
     "aggressor": "Buy", "timestamp": 10}},
    {"ts": 20, "symbol": "BTC-USDT", "feed": {"kind": "market", "type": "trade",
     "symbol": {"base": "BTC", "quote": "USDT"}, "price": "110", "quantity": "2",
     "aggressor": "Sell", "timestamp": 20}},
])

tm = TimeMachine("{}")
tm.command(json.dumps({"cmd": "load", "data": feed}))
snapshot = json.loads(tm.command(json.dumps({"cmd": "seek", "ts": 20})))
print(snapshot["symbols"]["BTC-USDT"]["last"])  # 110.0
```

### Surface

For the loop take `play`, with `from`, `to` and `step`; it returns the list in one go
([SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands)).
A spec that cannot be folded raises `ValueError`, a command that fails `RuntimeError`.

### Determinism

`play` and a loop of `seek` give equal snapshots, and so does running the cell again. The
sorting is done by `load`, so the lines of the recording may be in any order.

## Benchmark

Ten symbols of 1 000 events are rebuilt in about 1.6 ms, a hundred symbols of 10 000 in 182
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://timemachine.wickra.org/api/python>
- **Example:** [`examples/python/seek.py`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/python/seek.py)
- **Recipes:** [Cookbook.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/Cookbook.md)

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
