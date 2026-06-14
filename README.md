# Qt UDP Frame Reassembler

A reusable Qt 5/6 and C++17 component for rebuilding application-level messages that are split across multiple UDP datagrams.

It handles out-of-order fragments, interleaved batches, duplicate packets, incomplete-message timeouts, missing batch IDs, integrity validation, and 8-bit sequence wrap-around. The repository includes a Qt Widgets demo that sends real UDP traffic to localhost and lets each behavior be reproduced with one click.

> This public project uses a generic demo packet format. It contains no private FPGA protocol, production addresses, packet identifiers, calibration values, or company-specific logic.

## Why this exists

Large FPGA, embedded, telemetry, and data-acquisition payloads are often divided into multiple application packets before being sent over UDP. UDP itself does not reconstruct that application-level message, and packets may arrive out of order, be duplicated, be delayed, or never arrive.

This component keeps independent assemblies for each stream and batch, validates every fragment, joins payloads in fragment-index order, verifies the final size and CRC32, and publishes only forward-moving completed batches.

## Features

- Out-of-order UDP fragment reassembly
- Multiple interleaved batches without cross-contamination
- Identical duplicate-fragment suppression
- Conflicting duplicate and metadata detection
- Per-assembly timeout cleanup
- Configurable active-assembly and message-size limits
- Final message length and CRC32 validation
- Missing batch detection
- Late/old completed-batch suppression
- Correct unsigned 8-bit wrap-around (`254 → 255 → 0 → 1`)
- Independent stream IDs
- Qt signals for completed messages, missing batches, events, and statistics
- Qt Widgets UDP simulator and monitoring dashboard
- Qt Test coverage for core edge cases

## Demo scenarios

The included application can send these scenarios through a real localhost `QUdpSocket`:

1. Ordered fragments
2. Reversed/out-of-order fragments
3. An identical duplicate fragment
4. Two interleaved batches
5. A skipped batch ID
6. An incomplete batch that expires

## Architecture

```text
UDP datagram
    │
    ▼
PacketFormat::parse
    │  validates header, indexes, lengths and limits
    ▼
FrameReassembler
    ├── assembly[stream, batch]
    ├── duplicate/conflict detection
    ├── timeout and capacity cleanup
    ├── concatenate by fragment index
    ├── total-length + CRC32 validation
    └── per-stream batch-order guard
             │
             ▼
       messageReady(...)
```

## Build

Requirements:

- CMake 3.21+
- C++17 compiler
- Qt 6 or Qt 5 with Core, Network, Widgets, and Test modules

```bash
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Run the demo:

```bash
./build/frame_reassembler_demo
```

On a multi-config Windows generator, the executable is normally under `build/Release/`.

## Minimal integration

```cpp
#include "reassembly/framereassembler.h"

qfr::FrameReassembler reassembler;

connect(&reassembler,
        &qfr::FrameReassembler::messageReady,
        this,
        [](quint8 streamId, quint8 batchId, const QByteArray &message) {
            // Consume the fully reconstructed message.
        });

// Call this for each UDP datagram received by QUdpSocket.
reassembler.feedDatagram(datagram);
```

Use a periodic timer to remove incomplete messages promptly:

```cpp
connect(cleanupTimer, &QTimer::timeout, &reassembler, [&reassembler]() {
    reassembler.purgeExpired();
});
```

## Generic packet format

The demo protocol uses a 20-byte header containing:

- protocol magic and version
- stream ID and 8-bit batch ID
- fragment count and zero-based fragment index
- fragment payload length
- complete-message length
- complete-message CRC32

See [docs/PROTOCOL.md](docs/PROTOCOL.md) for the exact byte layout.

## Reassembly policy

The first completed batch for a stream becomes its synchronization point. Newer completed batches are delivered in unsigned 8-bit sequence order. Missing batch IDs are reported, while late batches are dropped so downstream displays and processors never move backwards.

This policy is useful for live acquisition where the newest complete frame matters more than waiting indefinitely for an older incomplete frame.

## Limits and safety

The defaults are intentionally bounded:

- 2-second incomplete-assembly timeout
- 64 active assemblies
- 4 MiB maximum reconstructed message
- 255 fragments per message, imposed by the demo header

All limits are configurable through `FrameReassembler::Limits`.

## Use cases

- FPGA and embedded-device data acquisition
- Industrial UDP telemetry
- Real-time sensor frames
- Qt network applications
- Packet-loss and ordering diagnostics
- Custom application protocols built on UDP

## License

MIT License. See [LICENSE](LICENSE).
