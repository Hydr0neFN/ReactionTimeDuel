[English](protocol.md) · **繁體中文**

# 通訊協定與公平計時

回到 [README](../README.zh-TW.md)。

韌體版本 V4.0.4，協定版本 4。所有裝置都用 ESP-NOW，固定在 Wi-Fi channel 6，並關閉省電模式。封包種類由第一個 byte 決定。

`GamePacket`，7 bytes，第一個 byte 是 `0x0A`：

| Byte | 欄位 | 意義 |
|------|------|------|
| 0 | `start` | 固定 `0x0A` |
| 1 | `dest_id` | `0x00` 主機、`0x01-04` 搖桿、`0x10` 顯示器、`0xFF` 全部 |
| 2 | `src_id` | 傳送端 ID |
| 3 | `cmd` | 指令 |
| 4 | `data_high` | 資料高位元組 |
| 5 | `data_low` | 資料低位元組 |
| 6 | `crc` | byte 0..5 的 CRC8 |

CRC8 的多項式是 `0x8C`（reflected），初始值 0。`StatePacket` 有 72 bytes，第一個 byte 是 `0x5A`，主機用它把完整的遊戲狀態送給顯示器。

| 指令 | Hex | 方向 | 資料 |
|------|-----|------|------|
| `CMD_OK` | 0x0B | host -> stick | 0 / 座位 1..4 |
| `CMD_REQ_ID` | 0x0D | stick -> host | version / patch |
| `CMD_ACK` | 0x0E | 雙向 | 0 / 被確認的指令 |
| `CMD_GAME_START` | 0x21 | host -> stick | 模式 / 搖晃目標 |
| `CMD_GO` | 0x22 | host -> stick | 16-bit age，單位 ms |
| `CMD_VIBRATE` | 0x23 | host -> stick | 0 / 時間 x 10 ms |
| `CMD_IDLE` | 0x24 | host -> stick | 0 |
| `CMD_COUNTDOWN` | 0x25 | host -> stick | 0 / 3、2、1 |
| `CMD_REACTION_DONE` | 0x26 | stick -> host | ms，`0xFFFF` = 犯規 |
| `CMD_SHAKE_DONE` | 0x27 | stick -> host | ms，`0xFFFF` = 逾時 |
| `CMD_SHAKE_PROGRESS` | 0x28 | stick -> host | 次數 / 目標 |
| `CMD_BEACON` | 0x29 | host -> all | 階段 / 搖桿遮罩 |
| `CMD_HEARTBEAT` | 0x2A | stick -> host | version / patch |
| `CMD_CFG_SET` | 0x40 | display -> host | key / value |
| `CMD_ACTION` | 0x41 | display -> host | 動作 / 參數 |
| `CMD_DISPLAY_HELLO` | 0x42 | display -> host | version / patch |
| `CMD_OTA_BEGIN` | 0x43 | host -> stick | version / patch |
| `CMD_OTA_STATUS` | 0x44 | stick -> host | 狀態 / 細節 |
| `CMD_DISPLAY_INFO` | 0x45 | display -> host | IP 最後一碼 / 狀態 |

## 公平計時

主機先記下 GO 的瞬間 `t0 = micros()`，然後用兩種方式送 `CMD_GO`。第一個封包是廣播，age 填 0，所有搖桿會在同一瞬間收到。接著再對每支參賽的搖桿各送一次單播，這次會檢查有沒有收到 ACK，每次重送都帶上 `age = (micros() - t0) / 1000`。

搖桿在等待 GO 的時候，只採用第一個有效的 `CMD_GO`，並算出 `go_time = rx_timestamp - age * 1000`。之後收到的重複封包只回 ACK；廣播封包則一律不回 ACK。這樣一來，漏收封包的人不會吃虧，也不會佔便宜。

GO 之前 1000 ms 內按下算搶跑，GO 當下按鈕已經按著也算搶跑。GO 之後 60 ms 內按下的不算。過了這段時間後，第一次有效按下就是成績，單位 ms，最小是 1。

重送規則、位址學習和協定的其他細節，請看 [DESIGN.md](DESIGN.md) 第 3、4 節。
