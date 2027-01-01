# `mqtt_stomp`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mqtt-stomp/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mqtt-stomp/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mqtt-stomp@v0.2.1 --name mqtt_stomp`
> **Docs & Benchmarks:** [blood-libs.github.io/mqtt-stomp/](https://blood-libs.github.io/mqtt-stomp/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.123 ms | 0.108 ms | Rust 1.13× faster |
| WASM32 `Oz` gz | 13.6 KiB | 13.0 KiB | +4% |
| Native ELF / RSS | 166.3 KiB / 1616 KiB | 317.5 KiB / 2284 KiB | -48% ELF |
| LLVM Tests | 24/24 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` sans-I/O **OASIS MQTT v3.1.1 & v5.0** binary wire codec, zero-allocation **MQTT §4.7 Topic Wildcard Matcher** (with MQTT 5.0 Shared Subscriptions), and **STOMP 1.2** frame codec.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies** (Blood `std` only).
- **Freestanding `wasm32-unknown-unknown`, BIR VM, and native LLVM compatible** — 100% pure sans-I/O codecs operating solely on in-memory `[u8]` / `str` slices with zero OS, network, or clock I/O.
- **Zero-allocation hot paths** — verified under **`@budget(max_heap_allocs: 0)`** for `peek_mqtt_packet`, `decode_varint_at`, `validate_mqtt_utf8`, `is_valid_topic_name`, `is_valid_topic_filter`, `is_shared_subscription`, `topic_matches`, and `next_stomp_frame`.
- **Full protocol depth** — all 15 MQTT control packets across v3.1.1 & v5.0, all 27 MQTT 5.0 property identifiers with duplicate/context/value validation, compact MQTT 5.0 reason-code omission, and all 15 STOMP 1.2 wire commands with exact header escaping and NUL-safe binary `content-length` framing.

## Installation

```sh
blood pkg add github:Blood-Libs/mqtt-stomp@v0.2.1
```

## Quick Examples

### 1. Zero-Alloc MQTT Stream Framing + MQTT 5.0 Packet Codec

```blood
let props: mqtt_stomp.MqttProperties = mqtt_stomp.MqttProperties.empty()
props.push(.ContentType("application/json"))
props.push(.MessageExpiryInterval(60u32))
props.push_user_property("region", "sa-east-1")

let pkt: mqtt_stomp.MqttPacket = .Publish(mqtt_stomp.PublishPacket {
    dup: false,
    qos: .AtLeastOnce,
    retain: false,
    topic: "sensors/room1/temp",
    packet_id: .Some(42u16),
    properties: props,
    payload: [123u8, 34u8, 116u8, 34u8, 58u8, 50u8, 51u8, 125u8],
})

let wire: Vec<u8> = mqtt_stomp.encode_mqtt_packet(pkt, .V5_0)?

// Zero-allocation TCP/WebSocket frame boundary scan
if mqtt_stomp.peek_mqtt_packet(wire) is .Complete { packet_type, total_len, .. } {
    assert packet_type == .Publish
    assert total_len == wire.len()
}

let decoded: mqtt_stomp.MqttPacket = mqtt_stomp.decode_mqtt_packet_exact(wire, .V5_0)?
assert decoded == pkt
```

### 2. Zero-Alloc OASIS MQTT §4.7 Topic Matcher & §4.8.2 Shared Subscriptions

```blood
assert mqtt_stomp.topic_matches("sport/tennis/player1/#", "sport/tennis/player1")
assert mqtt_stomp.topic_matches("sport/+/player1", "sport/tennis/player1")
assert mqtt_stomp.topic_matches("+/+", "/")
assert mqtt_stomp.topic_matches("/+", "/finance")
assert !mqtt_stomp.topic_matches("#", "$$SYS/monitor/Clients")
assert !mqtt_stomp.topic_matches("+/monitor/Clients", "$$SYS/monitor/Clients")
assert mqtt_stomp.topic_matches("$$SYS/#", "$$SYS/monitor/Clients")
assert mqtt_stomp.topic_matches("$$share/workers/sensors/+/temp", "sensors/room1/temp")
```

### 3. STOMP 1.2 Sans-I/O Codec (Escaped Headers, NUL-Safe Binary Bodies, Heart-beats)

```blood
let frame: mqtt_stomp.StompFrame = mqtt_stomp.StompFrame.new(.Send)
frame.push_header("destination", "/queue/events:v2")
frame.push_header("x-note", "line1\nline2\\end")
frame.body = [0x00u8, 0xCAu8, 0xFEu8, 0x00u8, 0x42u8] // embedded NUL bytes!

// Automatically emits `content-length:5` when body contains NUL bytes
let wire: Vec<u8> = mqtt_stomp.encode_stomp_frame(frame)?
assert mqtt_stomp.next_stomp_frame(wire) is .Complete { command: .Send, .. }

let parsed: mqtt_stomp.StompFrame = mqtt_stomp.parse_stomp_frame_exact(wire)?
assert parsed.header("destination") == .Some("/queue/events:v2")
assert parsed.header("content-length") == .Some("5")
assert parsed.body == [0x00u8, 0xCAu8, 0xFEu8, 0x00u8, 0x42u8]
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `error.blood` | `MqttError` (`@derive(Copy, Eq, Show)` + `.format()`), `StompError` (`@derive(Copy, Eq, Show)` + `.format()`) |
| `mqtt_varint.blood` | `MQTT_MAX_VARINT`, `MQTT_MAX_STR_LEN`, `PacketType`, `PacketScan`, `validate_fixed_header_flags`, `varint_encoded_len` *(0-alloc)*, `encode_varint`, `encode_varint_into`, `decode_varint_at` *(0-alloc)*, `peek_mqtt_packet` *(0-alloc)*, `validate_mqtt_utf8` *(0-alloc)*, `validate_mqtt_utf8_range` *(0-alloc)* |
| `mqtt_types.blood` | `ProtocolVersion` (`V3_1_1`, `V5_0`), `QoS` (`AtMostOnce`, `AtLeastOnce`, `ExactlyOnce`), `RetainHandling`, `ReasonCode` + all official `RC_*` constants, `is_valid_reason_code`, `validate_reason_code`, `LastWill`, `ConnectPacket`, `ConnAckPacket`, `PublishPacket`, `PubAckPacket`, `PubRecPacket`, `PubRelPacket`, `PubCompPacket`, `Subscription`, `SubscribePacket`, `SubAckPacket`, `UnsubscribePacket`, `UnsubAckPacket`, `DisconnectPacket`, `AuthPacket`, `MqttPacket` |
| `mqtt_props.blood` | All 27 `PROP_*` constants, `PropertyContext`, `MqttProperty` (all 27 variants), `MqttProperties` (`.empty`, `.push`, `.push_user_property`, typed accessors), `is_property_allowed`, `validate_properties`, `encode_properties`, `encode_properties_into`, `decode_properties_at` |
| `mqtt_topic.blood` | `SharedSubscriptionSpan`, `is_valid_topic_name` *(0-alloc)*, `is_valid_topic_filter` *(0-alloc)*, `is_shared_subscription` *(0-alloc)*, `split_shared_subscription` *(0-alloc)*, `topic_matches` *(0-alloc)* |
| `mqtt_codec.blood` | `encode_mqtt_packet`, `encode_mqtt_packet_into`, `decode_connect_packet`, `decode_mqtt_packet`, `decode_mqtt_packet_exact`, `decode_mqtt_stream` |
| `stomp.blood` | `StompCommand` (all 11 client + 4 server commands), `StompHeader`, `StompFrame`, `StompScan`, `StompStreamEvent`, `next_stomp_frame` *(0-alloc)*, `parse_stomp_frame`, `parse_stomp_frame_exact`, `parse_stomp_stream`, `encode_stomp_frame`, `encode_stomp_frame_with_content_length`, `encode_stomp_frame_into` |

## Specification Coverage

| Area | Coverage | Verification |
|---|---|---|
| **MQTT Variable Byte Integer & Fixed Header (§1.5.5, §2.1.3)** | **100%** — 1..4 byte VBI (`0..=268_435_455`), overlong & >4-byte rejection, reserved flags enforcement (`PUBREL`/`SUBSCRIBE`/`UNSUBSCRIBE` = `0b0010`, `PUBLISH` QoS != 3 & !(QoS==0 && DUP)) | Boundary tests, `@budget(max_heap_allocs: 0)` `peek_mqtt_packet`, byte-by-byte stream slicing property tests |
| **MQTT §1.5.4 Strict UTF-8** | **100%** — rejects NUL (`U+0000`), C0 (`U+0001..U+001F`), DEL/C1 (`U+007F..U+009F`), non-characters (`U+FDD0..U+FDEF`, `U+nFFFE`/`U+nFFFF`), surrogates, overlong sequences; preserves `U+FEFF` | Unit test matrix + wire `PUBLISH` NUL-topic rejection + `@budget(max_heap_allocs: 0)` |
| **MQTT v3.1.1 & v5.0 Control Packets (all 15)** | **100%** — `CONNECT`, `CONNACK`, `PUBLISH`, `PUBACK`, `PUBREC`, `PUBREL`, `PUBCOMP`, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `PINGREQ`, `PINGRESP`, `DISCONNECT`, `AUTH` (v5.0 only), compact v5.0 reason-code omission | Exhaustive v3.1.1 & v5.0 unit tests, multi-byte Remaining Length tests, `std.Tape` all-packet roundtrip & arbitrary byte fuzzing |
| **MQTT 5.0 Properties (all 27)** | **100%** — all 27 Table 2-4 identifiers, packet-context checking, zero-alloc duplicate rejection, value invariants, `AuthData` requires `AuthMethod`, repeatable `UserProperty` & `SubscriptionIdentifier` (PUBLISH) | All-27 standalone roundtrip + per-packet tests + negative invariant & boundary-bleed tests |
| **MQTT §4.7 Topic Matching & §4.8.2 Shared Subs** | **100%** — `+`, `#`, parent-level matching, empty levels (`+/+`, `/+`, `sport/+`), `$`-topic rule, `$share/{ShareName}/{filter}` | Full OASIS §4.7 official test table, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` algebraic invariants |
| **STOMP 1.2 Frame Codec** | **100%** — all 15 wire commands, `\r`/`\n`/`\c`/`\\` escaping, `CONNECT`/`CONNECTED` no-escape rule, repeated headers (first wins), NUL-safe binary `content-length`, LF/CRLF, heart-beat EOLs | Unit tests for all 15 commands & error paths, `@budget(max_heap_allocs: 0)` `next_stomp_frame`, `std.Tape` binary-NUL roundtrip & byte-by-byte slicing |

## Scope & Known Limitations

- **Sans-I/O wire codecs only:** Deliberately excludes TCP/TLS/WebSocket sockets, broker routing tables, QoS 1/2 in-flight retry state machines, and keep-alive timers so the package remains 100% pure (`caps: []`) and `wasm32-unknown-unknown` compatible.
- **MQTT 3.1 (MQIsdp level 3) omitted:** Targets the OASIS standards MQTT v3.1.1 (level 4) and MQTT v5.0 (level 5); legacy MQTT 3.1 (`MQIsdp`, level 3) is intentionally rejected.
- **STOMP 1.2 strict header escaping:** Enforces STOMP 1.2 header escaping (`\r`, `\n`, `\c`, `\\`) on all frames except `CONNECT` and `CONNECTED`; legacy STOMP 1.0 clients sending unescaped colons in `SEND`/`MESSAGE` headers will be rejected with `StompError.InvalidHeader`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.1` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bytes` 1 + `mqttbytes` 0.6.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`16159325807974802525`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 97-mqtt-stomp Benchmark Workload (OASIS MQTT v3.1.1 Binary Wire Stream Decoding)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.123 ms/call | 0.108 ms/call | Rust 1.13× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1616 KiB | 2284 KiB | -29% |
| **Native ELF binary** (stripped release) | 166.3 KiB | 317.5 KiB | -48% |
| **Release build time** (cold) | 1.8s | 3.1s | 1.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.205 ms/call | 0.168 ms/call | Rust 1.22× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 37.9 KiB / **14.3 KiB** | 36.6 KiB / 13.4 KiB | +7% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 31.1 KiB / **13.6 KiB** | 29.6 KiB / 13.0 KiB | +4% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.13×** natively (`0.123 ms` vs `0.108 ms`) and Rust leads **1.22×** in WASM32 (+4% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -29% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for open specification references.
