# Wickra Time Machine WASM examples

`scrub.html` is the video player at its smallest: a slider, two trades, and the market
before, between and after them.

## Build

```bash
wasm-pack build bindings/wasm --target web     # creates the pkg/ next to the binding
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/scrub.html>. The slider stays grey when the
file is opened directly, because the module behind it cannot be loaded then.

## Demos

| Demo | What it shows |
|------|---------------|
| `scrub.html` | Fields of the snapshot in a table, filled again at each move of the slider. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — putting it into a page of
  your own with npm and a bundler.
- [`docs/SNAPSHOTS.md`](../../docs/SNAPSHOTS.md) — everything else a frame could show.
