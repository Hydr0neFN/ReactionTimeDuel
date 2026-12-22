[English](README.md) · **繁體中文**

# 反應時間對決 (Reaction Time Duel)

一個鋁箱裡裝著四支握把搖桿、五個 LED 燈環和一塊觸控螢幕。燈環一變黃就按，最快的人贏這一回合；另一種玩法是比誰先把搖晃次數搖滿。最多 4 人。這個專案入選 Hanze Open Day 展出（耶）。

<img width="480" alt="打開的鋁箱：蓋子上是五個亮著的燈環和待機畫面，下面的泡棉裡放著四支搖桿" src="docs/img/case.jpg" />

## 一回合怎麼玩

預設由主機讓兩種遊戲輪流出現，也可以固定只玩其中一種。

- **反應。** 中央燈環分 4 段熄滅，每段長短隨機，等 3、5 或 7 秒後全滅，那一刻就是 GO。太早按算犯規。
- **搖晃。** 3-2-1 之後往任何方向搖，搖到目標（10、15 或 20 下），最先到的人贏。

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Idle
    Idle --> Join : 有搖桿按下
    Join --> Announce : 2 到 4 人
    Announce --> Countdown : 搖晃回合
    Announce --> Wait : 反應回合
    Countdown --> Shake
    Wait --> GO : 3、5 或 7 秒
    Shake --> Results
    GO --> Results
    Results --> Announce : 下一回合
    Results --> Final : 最後一回合
    Final --> Idle
```

加入、平手和計分規則見[遊戲規則](docs/game.zh-TW.md)。

## 漏掉一個封包，不該輸掉一回合

搖桿和主機之間走 ESP-NOW，封包偶爾會掉。如果 B 搖桿要等到重送才收到 GO，從收到的那一刻起算就錯了。所以每次重送都帶著「GO 已經過了多久」，搖桿收到後扣掉。

```mermaid
sequenceDiagram
    participant H as 主機
    participant A as 搖桿 A
    participant B as 搖桿 B
    Note over H: t0 = GO 的瞬間
    H->>A: GO 廣播，age 0
    H--xB: 同一個廣播，漏收
    H->>A: GO 單播，age = 現在 - t0
    A-->>H: ACK
    H->>B: GO 單播，age = 現在 - t0
    B-->>H: ACK
    Note over B: go_time = 收到時間 - age
    A->>H: 我的成績（ms）
    B->>H: 我的成績（ms）
```

按鈕判定規則和封包格式見[通訊協定](docs/protocol.zh-TW.md)。

## 搖晃次數改了三版才算得準

- 第一版在 ±2 g 量程下把三軸加速度直接相加。單一軸會飽和，所以只沿一個軸搖永遠算不到，方向相反的軸還會互相抵消。
- V4.0.3 改成 ±8 g、各軸扣掉重力，每超過一次 1.5 g 算一下。但真人用手搖，一去一回之間的數值常常降得不夠低，兩下就黏成一下。
- V4.0.4 改成超過 1.5 g 而且方向反轉才算一次。

畫面上的 1 次等於三次反轉，所以目標 10 下實際上要來回搖 15 次。

## 箱子裡

```mermaid
flowchart TD
    H["主機：ESP32<br/>遊戲、LED、音效、設定"]
    H <-->|"ESP-NOW，ch 6"| S["4 支搖桿：ESP8266<br/>按鈕、MPU-6050、馬達"]
    H <-->|"ESP-NOW"| D["顯示器：ESP32-S3<br/>800x480 觸控"]
    H --> L["5 個 12 顆燈環<br/>加 89 顆燈條"]
    P["手機或筆電"] -.->|"Wi-Fi：除錯頁與 OTA"| H
```

遊戲邏輯放在 `shared/rtd_core`，是純 C++11，韌體和 PC 上的測試編的是同一份程式碼。三種裝置都能 OTA 更新，由主機當中繼站。腳位、搖桿顏色和板子型號見[硬體與腳位](docs/hardware.zh-TW.md)。

<img width="600" alt="第一版的鋁箱放在實驗桌上，螢幕顯示 React Mode" src="docs/img/case-v1-bench.jpg" />

*第一版在工作桌上，還是 2.0 之前的畫面。*

## 編譯與測試

需要 PlatformIO Core、Python 3 和 USB 線。2.0 改了分割表，所以每個裝置第一次一定要用 USB 燒。Windows 上編 ESP32 的目標請用 PowerShell，或透過 `tools/rtd.py`。

```bash
python tools/rtd.py build                    # host, display and stick image
python tools/rtd.py flash host --port COM5   # also: display, stick1 .. stick4
python tools/rtd.py audio --port COM5        # the host's MP3 files
python tools/rtd.py test                     # game core tests on the PC
```

模擬器用虛擬時鐘和會掉包的無線電去跑真正的遊戲核心：29 個測試、723,242 個檢查點，其中包含 2000 場 fuzz。觸控、LED、音效和 OTA 不在測試範圍。完整指令和 macOS 編譯器的注意事項見[編譯、燒錄與測試](docs/build.zh-TW.md)。

## 公開活動前

repo 裡的 `RTD-Host` 基地台密碼只是範例值，而且 `debug_wifi` 預設是開的，所以基地台一直開著。

1. 在 `shared/rtd_core/src/RtdSecrets.h`（git 會忽略）寫上 `#define RTD_AP_PASS "your-password"`，至少 8 個字元，然後三種裝置全部重燒。
2. 在除錯頁把 `debug_wifi` 關掉，之後基地台只在維護模式才開。

## 文件

- [遊戲規則](docs/game.zh-TW.md)：階段、加入、平手、計分。
- [設定](docs/settings.zh-TW.md)：觸控螢幕上的所有選項。
- [OTA 更新](docs/ota.zh-TW.md)：搖桿、主機、顯示器、搖桿救援。
- [除錯與疑難排解](docs/debug.zh-TW.md)。
- [通訊協定與公平計時](docs/protocol.zh-TW.md)。
- [DESIGN.md](docs/DESIGN.md)：設計規格書（英文）。

## 致謝與授權

作者：

- **Dogari A.**（[@ihoneypot](https://github.com/ihoneypot)）：做手提箱外殼、箱內的 PCB 和配線、V1 的顯示器程式，也負責把大家的點子整合成一套設計。
- **Juan Y.**（[@Hydr0neFN](https://github.com/Hydr0neFN)）：韌體、通訊協定、遊戲邏輯，以及 2.0 改版。

MIT License

Hanze 標誌的版權屬於 Hanze University of Applied Sciences。檔案取自 Wikimedia Commons，授權為 CC BY-SA 2.5，這裡只用在開放日展示。

顯示器字型是 Montserrat，授權為 SIL Open Font License 1.1（見 `firmware/display/assets/fonts/OFL.txt`）。

函式庫：LVGL 8.3.11、ESP8266Audio 1.9.7、NeoPixelBus ^2.8.3。
