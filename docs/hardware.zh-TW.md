[English](hardware.md) · **繁體中文**

# 硬體與腳位

回到 [README](../README.zh-TW.md)。

三種裝置，一個 repo。

| 裝置 | 板子 | 數量 | 角色 |
|------|------|------|------|
| 主機 (Host) | ESP32 DevKit-C | 1 | 遊戲、LED、音效、設定、OTA 中繼站 |
| 搖桿 (Joystick) | ESP8266 ESP-12F | 最多 4 | 按鈕、MPU-6050、震動馬達 |
| 顯示器 (Display) | ESP32-S3 Waveshare 800x480 | 1 | 比賽畫面與設定 |

主機接了 5 個 12 顆 LED 的 NeoPixel 燈環（共 60 顆）給玩家用，另外有一條 89 顆 LED 的 WS2812B 氣氛燈條。

## 搖桿顏色

每支搖桿的 ID 和顏色都是固定的。第一次用 USB 燒錄時，ID 會寫進那支搖桿的 EEPROM。

| ID | 顏色 | 預設 MAC | USB 環境 |
|----|------|----------|----------|
| 1 | 白 (white) | BC:FF:4D:F9:F3:91 | `stick1` |
| 2 | 藍 (blue) | BC:FF:4D:F9:AE:29 | `stick2` |
| 3 | 紅 (red) | BC:FF:4D:F9:AC:42 | `stick3` |
| 4 | 黃 (yellow) | BC:FF:4D:F9:BE:62 | `stick4` |

## 主機腳位 (ESP32)

| 腳位 | 功能 |
|------|------|
| GPIO4 | NeoPixel 燈環資料線（5 個燈環，60 顆 LED） |
| GPIO16 | WS2812B 氣氛燈條資料線（89 顆 LED） |
| GPIO25 | I2S DOUT（音訊資料） |
| GPIO26 | I2S BCLK（位元時脈） |
| GPIO27 | I2S LRC（左右聲道時脈） |
| GPIO33 | 擴大機 GAIN，拉到 LOW 取最大增益 |
| GPIO0 | BOOT 鍵，按住 3 秒進入維護模式 |

音量是軟體調的，改的是 MP3 解碼器的增益（[DESIGN.md](DESIGN.md) 8）。

## 搖桿腳位 (ESP8266)

| 腳位 | 功能 |
|------|------|
| GPIO14 | 按鈕輸入，低電位觸發，用內建上拉 |
| GPIO12 | 震動馬達輸出 |
| GPIO4 | MPU-6050 SDA (I2C) |
| GPIO5 | MPU-6050 SCL (I2C, 400 kHz) |

## 顯示器腳位

RGB 面板的腳位照 Waveshare 板子的定義。觸控晶片是 GT911，接在 I2C0：

| 腳位 | 功能 |
|------|------|
| GPIO8 | GT911 SDA |
| GPIO9 | GT911 SCL (400 kHz) |
| GPIO4 | GT911 INT（reset 線接在 CH422G 擴充晶片上） |
