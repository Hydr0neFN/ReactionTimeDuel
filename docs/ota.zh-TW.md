[English](ota.md) · **繁體中文**

# OTA 更新

回到 [README](../README.zh-TW.md)。

用 USB 燒過第一次之後，每個裝置都能無線更新，主機是中繼站：它開一個自己的 Wi-Fi 基地台，提供映像檔和更新網頁。

## 維護模式

1. 先確認遊戲在待機。主機只能從 `PH_IDLE` 進入維護模式。
2. 按住主機的 BOOT 鍵 (GPIO0) 3 秒，或在顯示器的服務選單按 START UPDATE MODE（設定畫面 → STATUS 分頁 → SERVICE MENU）。
3. 用手機或筆電連上 Wi-Fi 基地台 `RTD-Host`。
4. 用瀏覽器打開主機的頁面 `http://<主機位址>`。這個位址是 ESP32 軟體基地台的預設值，即 [DESIGN.md 附錄 B](DESIGN.md#appendix-b--sharedrtd_coresrcrtdnetconfigh-copy-verbatim) 的 `RTD_HOST_IP`。

基地台密碼是 `RTD_AP_PASS`。repo 裡只放了範例值；自己的密碼寫在 `shared/rtd_core/src/RtdSecrets.h`（git 會忽略這個檔），內容是 `#define RTD_AP_PASS "your-password"`，至少 8 個字元，三種裝置都要用同一個密碼來 build。維護模式下 ESP-NOW 照樣在 channel 6 運作，所以搖桿和顯示器都還連得到。比賽進行中按 UPDATE JOYSTICKS 的話，主機會先中止比賽再進維護模式。要離開維護模式，可以按網頁上的 "Exit update mode"，或在顯示器上按 LEAVE UPDATE MODE；主機會重新開機。BOOT 鍵只能進維護模式、不能離開，因為 GPIO0 也接在 USB 序列埠的重置電路上，序列埠工具可能把它一直拉低。

## 搖桿（經由主機）

1. 在 PC 上執行 `python tools/rtd.py dist`，它會產生 `dist/host.bin`、`dist/joystick.bin` 和 `dist/display.bin`。
2. 進入維護模式，打開網頁。
3. 在 "Joystick firmware" 上傳 `dist/joystick.bin`。主機會換掉舊的映像檔，並顯示目前存的版本。
4. 按網頁上的 "Update joysticks now"，或顯示器上的 UPDATE JOYSTICKS。
5. 等它跑完。主機會照 ID 順序，對每一支在線而且版本不同的搖桿送 `CMD_OTA_BEGIN`。
6. 在網頁或顯示器上看進度。搖桿會連上基地台，向主機下載 `/fw/joystick.bin`，然後重新開機。
7. 確認結果。搖桿 120 秒內沒有回報就算失敗，主機接著更新下一支。

搖桿的 ID 不會變，因為 OTA 映像檔是從 EEPROM 讀 ID。版本已經相同的搖桿會回 `OTA_ST_UPTODATE`，主機就跳過它。

## 主機

1. 進入維護模式，打開網頁。
2. 在 "Host firmware" 上傳 `dist/host.bin`。
3. 等它跑完。主機把映像檔寫進沒在用的 OTA 區，檢查裡面有沒有 `RTDFW|host|` 標記，然後重新開機。

## 顯示器

1. 讓主機留在維護模式。顯示器會用 station 模式連上基地台，畫面切到服務選單，上面寫著 "Update mode: ON"。
2. 在網頁或服務選單的 UPDATE 頁確認顯示器的位址。
3. 在 "Display firmware" 上傳 `dist/display.bin`。瀏覽器會把檔案直接送到顯示器的 `POST /update`。
4. 等到出現 "ok"。顯示器會檢查 `RTDFW|display|` 標記，把開機分割區切到新的映像檔，然後重新開機。

新韌體的 UI 起來 10 秒後，顯示器才把它標成有效。沒標記成功的話，bootloader 會退回上一版。

## 用指令列更新

PC 不用手動設 IP：連上 Wi-Fi `RTD-Host` 後，主機會自動發一個位址給 PC。主機要先進維護模式，顯示器的位址由工具自己向主機查。

```bash
python tools/rtd.py ota display     # dist/display.bin -> 顯示器，顯示器會重開機
python tools/rtd.py ota sticks      # dist/joystick.bin -> 主機，主機再逐一更新在線的搖桿
python tools/rtd.py ota host        # dist/host.bin -> 主機，主機重開機後自動回到維護模式
```

主機更新完重開機後會自動回到維護模式，不過主機要排在搖桿前面更新，因為主機更新會蓋掉存好的搖桿映像檔。搖桿映像檔存進主機後，主機會整份讀回來比對大小和 MD5，不符就拒收。PlatformIO 裡也有同樣的步驟，target 叫 `ota`，會先建置再上傳（VS Code：Project Tasks、Custom、「OTA upload」）：

```bash
pio run -d firmware/display -t ota
pio run -d firmware/joystick -e stick -t ota
pio run -d firmware/host -t ota
```

## 搖桿救援

搖桿的韌體壞了，或一直加入不了的時候用：

1. 關掉搖桿電源。
2. 按住搖桿按鈕，再打開電源。
3. 繼續按住 5 秒。搖桿會直接進入 OTA 下載，並在 60 秒內持續嘗試連基地台。

## 公開活動前

請在 `shared/rtd_core/src/RtdSecrets.h` 設定自己的 `RTD_AP_PASS`，repo 裡的只是範例值。改完之後主機、搖桿和顯示器都要重燒。

另外把 `debug_wifi` 關掉（見[除錯](debug.zh-TW.md)），這樣基地台只會在維護模式開著。
