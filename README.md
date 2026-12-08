# what-locked-my-jvm

Your Java service is slow or frozen in production. If you restart it to add profiling flags you lose the bug.

`what-locked-my-jvm` (built as `wattom.jar`) is a hot-attach diagnostic agent for Java 21. You do not need to restart your service or pass startup flags.

WATTOM attaches to a live JVM and opens a terminal dashboard showing CPU usage, heap pools, TLAB allocation rates, thread deadlocks, pinned Java 21 virtual threads, and per-method p99 latency via `--trace`. Press Ctrl+C to detach and revert all instrumentation cleanly.

## Quickstart (Prebuilt Release)

Download `wattom.jar` from the [`v1.0.0` release](https://github.com/barthollomew/what-locked-my-jvm/releases/tag/v1.0.0) and attach it to any Java 21 process:

```bash
curl -LO https://github.com/barthollomew/what-locked-my-jvm/releases/download/v1.0.0/wattom.jar
java -jar wattom.jar --pid <PID>
```

Want to try it right now without a target app? `wattom.jar` bundles three chaos workloads (`NestedLockWorkload`, `PinningWorkload`, `CpuBurnWorkload`). Launch one and attach with method tracing:

```bash
java -cp wattom.jar io.wattom.workloads.NestedLockWorkload &
java -jar wattom.jar --pid $! --trace io.wattom.workloads.NestedLockWorkload#acquireNested
```

### Build from Source

```bash
./gradlew shadowJar
java -jar build/libs/wattom.jar --pid <PID>
```

## Live Dashboard Output

Captured from attaching to `NestedLockWorkload`:

```text
== WATTOM ==========================================================================================
CPU       JVM 0  %  [                         ]  Machine 2  %
G1        [#########################]    24MB / 80  MB
G1        [#########################]     3MB / 8   MB
G1        [                         ]     1MB / 15976MB
Pinned VT count=29   starvation=100.0%  carriers=15
Alloc     0B/sec
Tracer
  io.wattom.workloads.NestedLockWorkload#acquireNested: count=260 p99=100.3ms
```

## How It Works

WATTOM uses a dual-mode JAR design. The launcher uses the JDK Attach API (`VirtualMachine.attach`) to inject the agent into the target JVM.

Inside the target process, the agent runs lightweight collectors:
- **JFR Event Stream**: Subscribes to `jdk.VirtualThreadPinned`, `jdk.CPULoad`, and `jdk.ObjectAllocationInNewTLAB`.
- **Scheduled Poller**: Samples heap usage and checks thread deadlocks every 250ms.
- **ByteBuddy Tracer**: Inlines lightweight advice bytecode for method p99 latency tracking when requested.
- **Unix Domain Socket**: Pushes binary length-prefixed metric frames to the local terminal UI over `/tmp/wattom-{pid}.sock`.

## Test Suite

WATTOM includes 11 test classes to ensure reliability:

Unit tests:
- `CliArgsTest`
- `DeadlockDetectorTest`
- `PinningHandlerTest`
- `MethodLatencyStatsTest`
- `MethodTracerTest`
- `MetricCodecTest`
- `AnsiRendererTest`
- `BarChartTest`

Integration tests:
- `ChaosAttachIT`
- `NestedLockChaosIT`
- `PinningDetectionIT`

## Requirements

- Java 21 or higher on both launcher and target JVM
- Flight recorder enabled on target JVM
- Attach mechanism enabled on target JVM

## Running Tests

```bash
./gradlew clean test
```

See [RUNBOOK.md](RUNBOOK.md) for diagnostic guides and [ARCHITECTURE.md](ARCHITECTURE.md) for design details.
