<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-timemachine-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — Go

---

**Scrub the whole crypto market like a video — for Go. `go get github.com/wickra-lib/wickra-timemachine-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

`GET /snapshot?ts=1700000600`: a handler that rebuilds the market of that second out of the
day's recording is one `Command` long, and a cache in front of it is safe, because the
answer never changes.

## Install

```bash
go get github.com/wickra-lib/wickra-timemachine-go     # cgo; bring a C compiler
```

`lib/` in the module holds the engine per platform. Go programs on Windows load
`wickra_timemachine.dll` at the start, so ship it in the same folder.

### Building from this repository (contributors)

```bash
cargo build -p wickra-timemachine-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_timemachine.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	wickra "github.com/wickra-lib/wickra-timemachine-go"
)

func main() {
	tm, err := wickra.New("{}")
	if err != nil {
		panic(err)
	}
	defer tm.Close()

	feed := `{"ts":10,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"100","quantity":"1","aggressor":"Buy","timestamp":10}}` + "\n" +
		`{"ts":20,"symbol":"BTC-USDT","feed":{"kind":"market","type":"trade","symbol":{"base":"BTC","quote":"USDT"},"price":"110","quantity":"2","aggressor":"Sell","timestamp":20}}`

	data, _ := json.Marshal(feed)
	if _, err := tm.Command(`{"cmd":"load","data":` + string(data) + `}`); err != nil {
		panic(err)
	}
	resp, err := tm.Command(`{"cmd":"seek","ts":20}`)
	if err != nil {
		panic(err)
	}
	fmt.Println(resp) // the market snapshot reconstructed at ts=20
}
```

### Surface

`load` once, then `seek` or `play` as often as asked; their fields are in
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).
`New` returns an error for a spec it cannot fold. A recording with a broken line leaves
`err` nil and says `"ok":false`.

### Determinism

Two servers with the same recording answer the same request with the same bytes, so an
`ETag` made from the body works across them.

## Benchmark

The time depends on the events before the moment, not on the number of symbols: a million
events in about 182 ms, whether of ten symbols or of a hundred
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://timemachine.wickra.org/api/go>
- **Example:** [`examples/go/seek.go`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/go/seek.go)
- **Writing a recording:** [DATASETS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/DATASETS.md)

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
