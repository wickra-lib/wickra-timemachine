# Documentation

What happens between a recording and a snapshot. For the first seek in your language go to
[timemachine.wickra.org](https://timemachine.wickra.org), for the format of a recording
stay here.

| Page | What it answers |
|------|-----------------|
| [SEEK.md](SEEK.md) | What a seek does: the anchor window, the re-fold, and why it is O(1) per event |
| [SNAPSHOTS.md](SNAPSHOTS.md) | What a `MarketSnapshot` carries — book, tape, footprint, funding, indicators |
| [DATASETS.md](DATASETS.md) | The JSONL record format and how a recorded universe is assembled |
| [INDICATORS.md](INDICATORS.md) | Naming an indicator, its parameters, and which names the re-fold cannot drive |
| [DETERMINISM.md](DETERMINISM.md) | Why the same seek yields the same bytes, in every language |
| [Cookbook.md](Cookbook.md) | Worked timelines |

An indicator in a snapshot is computed as its page at
[docs.wickra.org](https://docs.wickra.org/Indicators-Overview) says, from the trade prices.
The crates are drawn in [`../ARCHITECTURE.md`](../ARCHITECTURE.md).

## Editing the docs

Recordings outlive releases, so `DATASETS.md` may grow and must not contradict itself: a
line that could be loaded before has to load after your change. Prove it with a seek in
[`../golden/`](../golden/README.md). For the website see
[wickra-timemachine-site](https://github.com/wickra-lib/wickra-timemachine-site).
