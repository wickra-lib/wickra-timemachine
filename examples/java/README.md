# Wickra Time Machine examples — Java

This is a Maven project with the [Java binding](../../bindings/java) as its dependency.
Install that locally, and build the engine, before the first run:

```bash
cargo build -p wickra-timemachine-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
```

## Run

```bash
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

The plugin forks a JVM for it, with native access switched on.

## The examples

| Example | What it does |
|---------|--------------|
| `src/main/java/org/wickra/timemachine/examples/Seek.java` | Seeks to the second of two trades and confirms that its price, 110, is in the snapshot. |
