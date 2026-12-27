<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/nuget.svg)](https://www.nuget.org/packages/Wickra.TimeMachine)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — C#

---

**Scrub the whole crypto market like a video — for C#. `dotnet add package Wickra.TimeMachine` — prebuilt native library, no system dependencies.**

When a customer asks why their order was filled at that price, your .NET support tool can
show the book as it was at that second, rebuilt from the recording.

## Install

```bash
dotnet add package Wickra.TimeMachine     # .NET 8 or later
```

The rebuilding is done by native code that comes in the package. Working on this repository
you build it with `cargo build -p wickra-timemachine-c --release`.

## Quick start

`golden/data/mini/events.jsonl` in the repository is a recording to try it with:

```csharp
using System.Text.Json;
using Wickra.TimeMachine;

const string spec = """
{"book_depth":10,"tape_cap":64,
 "indicators":[{"name":"Sma","params":[3]}],
 "snapshot_interval":256}
""";
string feed = File.ReadAllText("events.jsonl"); // one record a line

using var tm = new TimeMachine(spec);
tm.Command(JsonSerializer.Serialize(new { cmd = "load", data = feed }));
string snapshot = tm.Command("""{"cmd":"seek","ts":1700000600}""");
Console.WriteLine(snapshot); // AAA-USDT last at 100.3, bid 100.3, ask 100.6
```

A seek is a deterministic re-fold, not an interpolation: seeking backwards costs
what seeking forwards costs, and lands on the identical state. `play` streams a
range of instants and is exactly the sequence of individual seeks over the same
range — the tests in every binding hold those two equal.

Indicator names resolve through the `wickra-backtest` registry, so anything the
backtester can name works here with the same parameters. Names that read
something beyond the bar — an order book, a funding tick, a reference series, the
market cross-section — are refused with the feed they would have needed, because
the re-fold hands the indicators the trade print alone. Such a spec makes the constructor
throw `ArgumentException`; a command that fails returns `"ok":false`.

## Benchmark

A slider over 100 symbols with 1 000 events each gets a new snapshot from the core in about
16.5 ms, one frame at sixty a second
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://timemachine.wickra.org/api/csharp>
- **Reading a snapshot with `JsonElement`:** [`Program.cs`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/csharp/Seek/Program.cs)
- **Indicators the re-fold can and cannot drive:** [INDICATORS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/INDICATORS.md)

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
