# Third-Party Notices and Specification References

`mqtt_stomp` (`github:Blood-Libs/mqtt-stomp`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. OASIS MQTT Version 3.1.1
- **Reference:** OASIS Standard, *MQTT Version 3.1.1* (Plus Errata 01), December 2015 (<https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html>)
- **Scope:** Variable Byte Integer Remaining Length (§2.2.3), strict UTF-8 encoded strings (§1.5.3), fixed-header packet types & reserved flags (§2.2.2), all 14 MQTT v3.1.1 Control Packets (`CONNECT`, `CONNACK`, `PUBLISH`, `PUBACK`, `PUBREC`, `PUBREL`, `PUBCOMP`, `SUBSCRIBE`, `SUBACK`, `UNSUBSCRIBE`, `UNSUBACK`, `PINGREQ`, `PINGRESP`, `DISCONNECT`), v3.1.1 CONNACK/SUBACK return codes, username/password flag dependencies, and §4.7 Topic Names, Topic Filters, and wildcard matching.

### 2. OASIS MQTT Version 5.0
- **Reference:** OASIS Standard, *MQTT Version 5.0*, March 2019 (<https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html>)
- **Scope:** Variable Byte Integer (§1.5.5, rejecting overlong and >4-byte encodings), strict UTF-8 §1.5.4 validation (rejecting NUL `U+0000`, C0 `U+0001..U+001F`, DEL/C1 `U+007F..U+009F`, and Unicode non-characters `U+FDD0..U+FDEF` / `U+nFFFE` / `U+nFFFF`), all 15 Control Packets including `AUTH` (type 15), compact reason-code/property omission on `PUBACK`/`PUBREC`/`PUBREL`/`PUBCOMP`/`DISCONNECT`/`AUTH`, all 27 official Table 2-4 Properties with per-packet context & duplicate validation, all official Table 2-6 Reason Codes, Topic Alias empty-topic publishing, Subscription Options (`no_local`, `retain_as_published`, `retain_handling`), §4.7 topic wildcard matching including `$`-topic isolation, and §4.8.2 Shared Subscriptions (`$share/{ShareName}/{filter}`).

### 3. STOMP Protocol Specification Version 1.2
- **Reference:** *STOMP Protocol Specification, Version 1.2*, October 2012 (<https://stomp.github.io/stomp-specification-1.2.html>)
- **Scope:** All 11 client commands (`CONNECT`, `STOMP`, `SEND`, `SUBSCRIBE`, `UNSUBSCRIBE`, `BEGIN`, `COMMIT`, `ABORT`, `ACK`, `NACK`, `DISCONNECT`) and all 4 server commands (`CONNECTED`, `MESSAGE`, `RECEIPT`, `ERROR`), LF & CRLF line endings, header value/key escaping (`\r`, `\n`, `\c`, `\\`) with the STOMP 1.2 `CONNECT`/`CONNECTED` no-escape compatibility rule, first-header-wins repeated header semantics, NUL-safe binary payloads via `content-length`, NUL-terminated frames, and inter-frame heart-beat EOLs (`\n` / `\r\n`).

## Trademarks

OASIS and MQTT are trademarks of OASIS Open. All other trademarks belong to their respective owners. This project is an independent clean-room implementation and is not affiliated with or endorsed by OASIS or the STOMP project.
