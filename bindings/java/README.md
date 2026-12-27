<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Time Machine — scrub the whole crypto market like a video" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/ci.svg)](https://github.com/wickra-lib/wickra-timemachine/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-timemachine)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-timemachine)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-timemachine/license.svg)](https://github.com/wickra-lib/wickra-timemachine#license)

# Wickra Time Machine — Java

---

**Scrub the whole crypto market like a video — for Java. `org.wickra:wickra-timemachine` — prebuilt native library inside the jar, no JNI, no system dependencies.**

Best-execution reports need the market as it stood when the order arrived. Keep the feed,
and this class gives you book, tape and funding for any timestamp in it.

## Requirements

At least JDK 22. Add `--enable-native-access=ALL-UNNAMED` where you start your application;
the replay runs in a native library.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-timemachine</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-timemachine:0.2.3")
```

That library is part of the jar for every platform. To test a change to it, run
`cargo build -p wickra-timemachine-c` and pass `-Dnative.lib.dir=target/debug`.

## Quick start

```java
import org.wickra.timemachine.TimeMachine;

String feed = "{\"ts\":10,\"symbol\":\"BTC-USDT\",\"feed\":{\"kind\":\"market\","
    + "\"type\":\"trade\",\"symbol\":{\"base\":\"BTC\",\"quote\":\"USDT\"},"
    + "\"price\":\"100\",\"quantity\":\"1\",\"aggressor\":\"Buy\",\"timestamp\":10}}\\n"
    + "{\"ts\":20,\"symbol\":\"BTC-USDT\",\"feed\":{\"kind\":\"market\","
    + "\"type\":\"trade\",\"symbol\":{\"base\":\"BTC\",\"quote\":\"USDT\"},"
    + "\"price\":\"110\",\"quantity\":\"2\",\"aggressor\":\"Sell\",\"timestamp\":20}}";

try (TimeMachine tm = new TimeMachine("{}")) {
    tm.command("{\"cmd\":\"load\",\"data\":\"" + feed + "\"}");
    String snapshot = tm.command("{\"cmd\":\"seek\",\"ts\":20}");
    System.out.println(snapshot); // the market snapshot reconstructed at ts=20
}
```

### Surface

The feed goes into `load` as a JSON string, therefore the escaped quotes above; a JSON
library writes them for you. `play` returns a list of snapshots at equal steps, see
[SEEK.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/SEEK.md#commands).
Only a wrong spec throws, `IllegalArgumentException`; other mistakes come back beside
`"ok":false`.

### Determinism

Nothing is interpolated and nothing is estimated. A report made again next year from the
same recording is the same report.

## Benchmark

About 16.5 ms in the core to rebuild ten symbols from 10 000 events each
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://timemachine.wickra.org/api/java>
- **Example:** [`Seek.java`](https://github.com/wickra-lib/wickra-timemachine/blob/main/examples/java/src/main/java/org/wickra/timemachine/examples/Seek.java)
- **How exact a rebuilt moment is:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-timemachine/blob/main/docs/DETERMINISM.md)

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
