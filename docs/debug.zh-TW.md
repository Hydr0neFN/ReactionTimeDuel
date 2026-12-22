[English](debug.md) · **繁體中文**

# 除錯與疑難排解

回到 [README](../README.zh-TW.md)。

不用每台裝置都接 USB。搖桿和顯示器會用無線把自己的狀況回報給主機，主機再把全部資料放在一個網頁上。

## 主機除錯頁

1. 用手機或筆電連上 Wi-Fi `RTD-Host`。
2. 打開 `http://<主機位址>/debug`（即 `RTD_HOST_IP`，見 [DESIGN.md 附錄 B](DESIGN.md#appendix-b--sharedrtd_coresrcrtdnetconfigh-copy-verbatim)）。

頁面每秒更新一次，內容有三塊：

- 主機計數器：收到的封包數、丟掉的封包數、壞封包數、各裝置的傳送失敗次數、最近 10 秒內跑最久的一次 loop、剩餘 heap、上次重開機的原因。
- 裝置列表（四支搖桿加顯示器）：每台多久沒出聲，以及它回報的數值。
- 事件紀錄：phase 切換、玩家加入、每個遊戲封包的收發。把 **TRACE** 打開，beacon、heartbeat 和診斷回報也會列出來。

| 回報的數值 | 意思 |
|---|---|
| `fw_version`、`reset_reason`、`uptime_min`、`heap_kb` | 韌體版本、上次重開機的原因、開機後幾分鐘、剩餘 heap |
| `rx_drop`、`tx_fail`、`bad_frame` | 開機以來的無線錯誤次數（最多記到 255） |
| `loop_max_ms`、`link_gap_ds` | 上次回報之後最久的一次 loop，以及沒收到主機封包的最長時間（單位 0.1 秒） |
| `btn_edges`、`btn_drop`、`stick_state`、`mpu_ok` | 搖桿才有：按鈕按下次數、漏掉的次數、目前狀態、加速度計有沒有回應 |
| `shake_count`、`shake_peak_max_dg`、`shake_peak_min_dg`、`shake_peak_avg_dg`、`shake_soft_max_dg` | 只有搖桿會送，內容是上一個搖晃回合的校正資料：算到的次數、有算到的搖晃的峰值（最高、最低、平均），以及沒過門檻的搖晃中最大的一次。峰值單位是 0.1 g（15 就是 1.5 g 的門檻） |
| `snap_per_10s`、`touch_ok`、`ota_state`、`screen` | 顯示器才有：10 秒內收到幾個狀態封包、觸控晶片有沒有回應、OTA 狀態、畫面上的 phase |

每台裝置一秒只送一個數值，整列要 18 秒左右才會填滿。搖桿只在待機時回報，比賽進行中不送。

## 除錯 Wi-Fi

`debug_wifi` 這個設定開著的時候，基地台和除錯頁在每個 phase 都能用。2.0 預設是開的。不在維護模式時，網頁只能看：上傳韌體、啟動搖桿 OTA 和離開維護模式都會回 `409`。

要切換，按除錯頁上的按鈕，或在序列埠輸入 `w`。下次開機才生效。`debug_wifi` 關掉之後，基地台跟以前一樣，只在維護模式才開。

## 主機序列埠

只要把主機接上 USB，用 115200 baud 開序列埠就看得到輸出，例如 `python tools/rtd.py monitor`。每個事件會印一行 `[EVT]`。按鍵：`?` 說明、`s` 狀態、`l` 印出全部事件紀錄、`t` 開關 trace、`w` 開關除錯 Wi-Fi。

## 顯示器上的診斷面板

按住顯示器上的連線圖示 3 秒，角落會跳出一個小面板，列出韌體版本、連線狀態、10 秒內的狀態封包數、無線錯誤次數、UI 更新耗時最長的一次、剩餘 heap 和重開機原因。再按住 3 秒就收起來。

## 顯示器上的服務選單

按住齒輪 1 秒進設定畫面，切到 STATUS 分頁，按 **SERVICE MENU** 就會打開服務選單。主機進維護模式時，顯示器會自動切到這個畫面。裡面有四頁：

- **UPDATE**：基地台名稱、密碼和網址、顯示器的位址、OTA 狀態和進度，還有 START / LEAVE UPDATE MODE 和 UPDATE JOYSTICKS 兩顆按鈕。
- **STICKS**：每支搖桿一列，列出顏色、連線、多久沒收到它的封包、韌體版本、封包數、各種錯誤次數、loop 時間、沒收到主機封包的最長時間、目前狀態和感測器。
- **HOST**：主機的計數器、基地台有沒有開、連了幾台裝置，還有除錯 Wi-Fi 的開關。
- **DISPLAY**：顯示器自己的計數器，以及主機這邊看到的顯示器狀況。

除錯 Wi-Fi 的開關要等主機下次開機才生效。

## 從 PC 看

```
python tools/rtd.py debug              # 抓一次狀態和事件紀錄，存到 logs/
python tools/rtd.py debug --watch 2    # 每 2 秒抓一次
python tools/rtd.py monitor            # 主機序列埠
python tools/rtd.py ports              # 列出序列埠
```

執行 `debug` 之前，PC 要先連上 `RTD-Host`。

## 疑難排解

- **搖桿加入不了。** 先確認主機在 `PH_IDLE`，而且搖桿有 ID。用 USB 燒一次 `stick1`..`stick4`，讓 ID 寫進 EEPROM。
- **馬達每 2 秒震一下，搖桿沒有其他反應。** 這支搖桿沒有有效的 ID：EEPROM 裡沒有紀錄，MAC 對照表也找不到。用四個 `stickN` 環境的其中一個重燒。
- **顯示器顯示 "CONNECTING TO HOST..."。** 顯示器已經 2000 ms 沒收到有效的狀態封包。檢查主機電源、兩邊的韌體版本，並確認兩邊都在 channel 6、省電模式關閉。
- **OTA 失敗。** 映像檔種類要對：主機檢查 `RTDFW|joystick|` 或 `RTDFW|host|`，顯示器檢查 `RTDFW|display|`，種類不對會被擋下來。搖桿連不上基地台的話，120 秒後逾時；這時改用開機按住 5 秒的救援方式。
- **在 Git Bash 編譯失敗。** PlatformIO 的 ESP32 工具鏈不支援 MSYS。改在 PowerShell 執行，或用會清掉 `MSYSTEM` 的 `python tools/rtd.py`。
- **找不到 `lv_conf.h`。** 顯示器專案把 `lv_conf.h` 放在 `firmware/display/lib`，並加了 `-Ilib` 和 `LV_CONF_INCLUDE_SIMPLE`。請用 `firmware/display/platformio.ini` 編譯，不要搬動這個檔案。
- **找不到 `pio`。** 安裝 PlatformIO Core，並把 `pio` 加進 PATH。
- **測試停在 "no C++ compiler found"。** 設定 `CXX`，或安裝 g++ 或 clang++。腳本也會找 `C:/msys64/mingw64/bin/g++.exe`。
