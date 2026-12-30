# Changelog

All notable changes to `mqtt_stomp` are documented in this file.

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
