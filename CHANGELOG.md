# Changelog

All notable changes to `mqtt_stomp` are documented in this file.

## [0.2.1] - 2026-12-31

### Performance
- **Inline Hot-Path Packet Decoder Split (`mqtt_codec.blood`, `mqtt_varint.blood`):**
  - Split `decode_mqtt_packet` into a compact `@inline` hot path (`PUBLISH`, compact 2-byte `PUBACK`/`PUBREC`/`PUBREL`/`PUBCOMP`, `PINGREQ`/`PINGRESP`, compact `DISCONNECT`, and v3.1.1 `CONNACK`) delegating rarer/multi-item packets (`CONNECT`, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `AUTH`, MQTT 5.0 bodies with properties) to `decode_mqtt_packet_other`. This enables LLVM SROA to eliminate the large `MqttPacket` sret return copy and constant-fold `ProtocolVersion` in streaming decode loops.
  - Streamlined `read_mqtt_topic_str` SIMD scan to a single `u8x16` + scalar loop for typical short IoT topics.

## [0.2.0] - 2026-12-31

### Performance
- **Inline MQTT Fixed Header & 1–2 Byte Varint Fast Path (`mqtt_codec.blood`, `mqtt_varint.blood`):**
  - Eliminated intermediate `PacketScan` boxing, `Result` wrapping, and double header parsing in `decode_mqtt_packet` and `decode_mqtt_stream`, dispatching `PUBLISH` first with inline 1-byte and 2-byte Remaining Length decoding.
  - Upgraded `read_u16_be` / `read_u32_be` to `@inline(always) @overflow(wrap)` using intrinsic `std.bytes.load_u16_be` / `load_u32_be`, and unrolled 1–4 byte `encode_varint_into`.
- **Single-Pass SIMD MQTT §1.5.4 UTF-8 + Wildcard Validation (`mqtt_varint.blood`, `mqtt_topic.blood`):**
  - Added `u8x32`/`u8x16` SIMD `in_range(0x2C, 0x7E)` fused topic reader (`read_mqtt_topic_str`) proving valid ASCII UTF-8, absence of C0/DEL control bytes, and absence of `+`/`#` wildcards in one pass — eliminating 3 redundant passes per `PUBLISH` and `CONNECT` Will topic.
  - Added SIMD `in_range(0x20, 0x7E)` fast path in `validate_mqtt_utf8_range` and `read_mqtt_str`, plus SIMD `find_byte`/`find_byte2` prevalidated topic filter validation (`is_valid_topic_filter_prevalidated`).
- **Zero-Intermediate-Buffer Encoders & Empty Properties Fast Path (`mqtt_codec.blood`, `mqtt_props.blood`):**
  - Encoded `PUBLISH`, `CONNACK`, `PUBACK`/`PUBREC`/`PUBREL`/`PUBCOMP`, `DISCONNECT`, and `AUTH` directly into `out` with pre-computed `reserve` (zero temporary `body` heap buffer).
  - Added 1-byte fast path in `decode_properties_at` and `encode_properties_into` when `prop_len == 0` / `props.is_empty()` with zero `Vec` allocation, and pre-sized `Vec.with_capacity` for `PUBLISH` payloads, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, and `UNSUBACK`.
- **SIMD STOMP 1.2 Scanner & Zero-Copy Unescape Fast Path (`stomp.blood`):**
  - Replaced scalar EOL, colon, NUL, and backslash scanning loops with `std.bytes.find_byte` / `find_byte2` SIMD, upgraded `validate_stomp_utf8_range` to `std.bytes.validate_utf8`, and skipped intermediate `Bytes` allocation in `decode_header_segment` when no `\` escape is present.

## [0.1.0] - 2026-12-30

### Added
- **MQTT Variable Byte Integer, Strict UTF-8 §1.5.4 & Zero-Alloc Framing (`mqtt_varint.blood`, `error.blood`):**
  - Exact MQTT Variable Byte Integer encoder/decoder (`0..=268_435_455`, 1..4 bytes) rejecting overlong encodings and >4-byte sequences.
  - Strict OASIS MQTT §1.5.4 UTF-8 validator rejecting NUL (`U+0000`), C0 (`U+0001..U+001F`), DEL/C1 (`U+007F..U+009F`), non-characters (`U+FDD0..U+FDEF`, `U+nFFFE`/`U+nFFFF`), surrogates, and overlong UTF-8 while preserving `U+FEFF` (BOM).
  - Zero-allocation incremental stream scanner `peek_mqtt_packet(buf: [u8]) -> PacketScan` verified under `@budget(max_heap_allocs: 0)`.
- **Complete MQTT v3.1.1 & v5.0 Binary Wire Codec (`mqtt_types.blood`, `mqtt_props.blood`, `mqtt_codec.blood`):**
  - All 15 official Control Packets (`Connect`, `ConnAck`, `Publish`, `PubAck`, `PubRec`, `PubRel`, `PubComp`, `Subscribe`, `SubAck`, `Unsubscribe`, `UnsubAck`, `PingReq`, `PingResp`, `Disconnect`, `Auth`) with strict fixed-header flag enforcement per §2.1.3 (`PUBREL`/`SUBSCRIBE`/`UNSUBSCRIBE` require `0b0010`; `PUBLISH` rejects `QoS == 3` and `DUP && QoS == 0`).
  - All 27 official MQTT 5.0 Properties (`MqttProperty`, `MqttProperties`) with per-packet context checking, zero-alloc `u64` bitmask duplicate rejection, value invariant checks (`ReceiveMaximum != 0`, `TopicAlias != 0`, `MaximumPacketSize != 0`, `SubscriptionIdentifier != 0`, `MaximumQoS <= 1`, `PayloadFormatIndicator <= 1`, wildcard-free `ResponseTopic`, `AuthData` requiring `AuthMethod`), and multiple `UserProperty` / `SubscriptionIdentifier` support.
  - Compact MQTT 5.0 encoding/decoding for `PUBACK`, `PUBREC`, `PUBREL`, `PUBCOMP`, `DISCONNECT`, and `AUTH` (omitting `0x00` reason code and empty property lengths on encode; accepting compact and explicit wire forms on decode).
  - Version-agnostic `decode_connect_packet`, single-packet `decode_mqtt_packet` / `decode_mqtt_packet_exact`, and multi-packet `decode_mqtt_stream`.
- **Zero-Alloc MQTT Topic Validator & Wildcard Matcher (`mqtt_topic.blood`):**
  - `is_valid_topic_name`, `is_valid_topic_filter`, `is_shared_subscription`, `split_shared_subscription`, and `topic_matches` faithfully implementing OASIS MQTT 5.0 §4.7 & §4.8.2 (`+`, `#`, parent-level match, empty levels, `$`-topic isolation, and `$share/{ShareName}/{filter}` shared subscriptions), all verified under `@budget(max_heap_allocs: 0)`.
- **STOMP 1.2 Sans-I/O Frame Codec (`stomp.blood`):**
  - All 15 official STOMP 1.2 wire commands (11 client: `CONNECT`, `STOMP`, `SEND`, `SUBSCRIBE`, `UNSUBSCRIBE`, `BEGIN`, `COMMIT`, `ABORT`, `ACK`, `NACK`, `DISCONNECT`; 4 server: `CONNECTED`, `MESSAGE`, `RECEIPT`, `ERROR`).
  - Exact STOMP 1.2 header escaping (`\r`, `\n`, `\c`, `\\`) with the `CONNECT`/`CONNECTED` no-escape compatibility caveat, repeated header preservation (first wins), NUL-safe binary payloads via automatic or explicit `content-length`, LF/CRLF line endings, and inter-frame heart-beat EOLs (`\n` / `\r\n`).
  - Zero-allocation incremental stream scanner `next_stomp_frame(buf: [u8]) -> StompScan` verified under `@budget(max_heap_allocs: 0)`, plus `parse_stomp_frame`, `parse_stomp_frame_exact`, `parse_stomp_stream`, `encode_stomp_frame`, and `encode_stomp_frame_with_content_length`.
- **Verification Suite:** 24 Blood tests covering all 15 MQTT packets in v3.1.1 & v5.0, all 27 properties, all OASIS §4.7 topic matching examples, all 15 STOMP 1.2 commands and framing rules, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property/fuzz test suites.
