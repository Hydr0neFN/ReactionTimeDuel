**English** · [繁體中文](protocol.zh-TW.md)

# Protocol and fair timing

Back to the [README](../README.md).

Firmware V4.0.4, protocol version 4. All devices use ESP-NOW on Wi-Fi channel 6 with power save off. The first byte selects the frame type.

`GamePacket`, 7 bytes, first byte `0x0A`:

| Byte | Field | Meaning |
|------|-------|---------|
| 0 | `start` | always `0x0A` |
| 1 | `dest_id` | `0x00` host, `0x01-04` stick, `0x10` display, `0xFF` all |
| 2 | `src_id` | sender ID |
| 3 | `cmd` | command byte |
| 4 | `data_high` | data high byte |
| 5 | `data_low` | data low byte |
| 6 | `crc` | CRC8 over bytes 0..5 |

CRC8 is polynomial `0x8C` (reflected), init 0. `StatePacket` is 72 bytes, first byte `0x5A`, and carries the full game snapshot from the host to the display.

| Command | Hex | Direction | Data |
|---------|-----|-----------|------|
| `CMD_OK` | 0x0B | host -> stick | 0 / slot 1..4 |
| `CMD_REQ_ID` | 0x0D | stick -> host | version / patch |
| `CMD_ACK` | 0x0E | both | 0 / acked command |
| `CMD_GAME_START` | 0x21 | host -> stick | mode / shake target |
| `CMD_GO` | 0x22 | host -> stick | 16-bit age in ms |
| `CMD_VIBRATE` | 0x23 | host -> stick | 0 / duration x 10 ms |
| `CMD_IDLE` | 0x24 | host -> stick | 0 |
| `CMD_COUNTDOWN` | 0x25 | host -> stick | 0 / 3, 2, 1 |
| `CMD_REACTION_DONE` | 0x26 | stick -> host | ms, `0xFFFF` = penalty |
| `CMD_SHAKE_DONE` | 0x27 | stick -> host | ms, `0xFFFF` = timeout |
| `CMD_SHAKE_PROGRESS` | 0x28 | stick -> host | count / target |
| `CMD_BEACON` | 0x29 | host -> all | phase / stick masks |
| `CMD_HEARTBEAT` | 0x2A | stick -> host | version / patch |
| `CMD_CFG_SET` | 0x40 | display -> host | key / value |
| `CMD_ACTION` | 0x41 | display -> host | action / argument |
| `CMD_DISPLAY_HELLO` | 0x42 | display -> host | version / patch |
| `CMD_OTA_BEGIN` | 0x43 | host -> stick | version / patch |
| `CMD_OTA_STATUS` | 0x44 | stick -> host | status / detail |
| `CMD_DISPLAY_INFO` | 0x45 | display -> host | last IP octet / state |

## Fair Timing

The host fixes the GO instant `t0 = micros()` and then sends `CMD_GO` in two ways. The first frame is a broadcast with age 0, so all sticks receive it at the same instant. The second frame is a unicast to each active stick, with ACK tracking, and every retransmission carries `age = (micros() - t0) / 1000`.

A stick takes the first valid `CMD_GO` while it waits and computes `go_time = rx_timestamp - age * 1000`. Later copies only get an ACK, and a broadcast is never ACKed. A lost frame therefore gives no advantage.

A falling edge in the 1000 ms before GO is a false start, and so is a button that is down at GO. Falling edges in the first 60 ms after GO are ignored. The first valid edge after that window gives the result in ms, minimum 1.

Reliability rules, address learning and the rest of the protocol are in [DESIGN.md](DESIGN.md) sections 3 and 4.
