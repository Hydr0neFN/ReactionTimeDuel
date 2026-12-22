[English](build.md) · **繁體中文**

# 編譯、燒錄與測試

回到 [README](../README.zh-TW.md)。

## 事前準備

- PlatformIO Core，`pio` 要在 PATH 裡。
- Python 3。
- USB 線：每個裝置第一次燒錄都要用。
- 跑測試需要 C++ 編譯器。`tools/run_tests.py` 會依序找 `CXX`、PATH 裡的 `g++`、`C:/msys64/mingw64/bin/g++.exe`，最後才找 `clang++`。

## Windows：ESP32 要在 PowerShell 編譯

在 Windows 上編 ESP32 的目標請用 PowerShell，別用 Git Bash，因為 PlatformIO 的 ESP32 工具鏈不支援 MSYS。`tools/rtd.py` 呼叫 `pio` 之前會先清掉 `MSYSTEM`，所以從 Git Bash 執行這支腳本也沒問題。

## 第一次一定要用 USB 燒

2.0 改了每個裝置的分割表，所以每個裝置第一次燒 2.0 都必須走 USB：

- 主機：兩個 1.25 MB 的 OTA 區，加一個 1.375 MB 的 SPIFFS（`firmware/host/partitions.csv`）；
- 顯示器：8 MB flash，兩個 3.625 MB 的 OTA 區（`firmware/display/partitions.csv`）；
- 搖桿：`eagle.flash.4m2m.ld` 提供的兩個 1 MB OTA 區。

用 USB 燒過一次之後，每個裝置都能無線更新，做法見 [OTA 更新](ota.zh-TW.md)。

## 用 VS Code 加 PlatformIO

Repo 根目錄沒有 `platformio.ini`，三個裝置各自在 `firmware/` 底下有自己的專案，所以直接開根目錄，PlatformIO 會認不出來。請開 `ReactionTimeDuel.code-workspace`（File > Open Workspace from File），PlatformIO 就會列出主機、搖桿、顯示器三個專案。編譯或燒錄前，先在下方狀態列選好要用哪個專案。

## 用 tools/rtd.py

```
python tools/rtd.py build                    # host, display and stick image
python tools/rtd.py build host               # one target
python tools/rtd.py flash host --port COM5
python tools/rtd.py flash display --port COM5
python tools/rtd.py flash stick1 --port COM5  # stick 1, writes the ID
python tools/rtd.py flash stick2 --port COM5
python tools/rtd.py flash stick3 --port COM5
python tools/rtd.py flash stick4 --port COM5
python tools/rtd.py audio --port COM5         # host MP3 file system
python tools/rtd.py test                      # native core tests
python tools/rtd.py dist                      # build all, copy to dist/
python tools/rtd.py ota display|sticks|host   # send an image over the air (see OTA)
```

`--port` 可以不給，PlatformIO 會自己挑序列埠。

## 直接用 PlatformIO

```
pio run -d firmware/host                  # build the host
pio run -d firmware/host -t upload        # USB flash the host
pio run -d firmware/host -t uploadfs      # USB upload the MP3 file system
pio run -d firmware/display -t upload     # USB flash the display
pio run -d firmware/joystick -e stick1    # build one stick image
pio run -d firmware/joystick -e stick1 -t upload   # USB flash stick 1
pio run -d firmware/joystick -e stick     # the one OTA image
```

## 搖桿

`stick1` 到 `stick4` 是 USB 用的映像檔，燒完第一次開機時會把自己的 ID 寫進 EEPROM。`stick` 是四支搖桿共用的 OTA 映像檔，本身不帶 ID，開機時從 EEPROM 讀。

## 主機音效

`python tools/rtd.py audio` 會把 MP3 檔案系統（24 個檔案）上傳到主機。主機存的搖桿映像檔放在沒在執行的那個 OTA 區，主機一更新就會被蓋掉，所以更新順序是主機、顯示器、搖桿。

## Repo 目錄

```
ReactionTimeDuel/
  docs/DESIGN.md           normative design (sections 1 to 12)
  shared/rtd_core/         library shared by all three firmwares and tests
    src/RtdProtocol.h      wire format, commands, settings, state packet
    src/RtdNetConfig.h     default MACs, AP name and password
    src/HostGame.h/.cpp    host game state machine
    src/StickLogic.h/.cpp  joystick state machine
    src/DisplayLink.h/.cpp display link logic
  firmware/host/           ESP32 Arduino project (game, LEDs, audio, OTA)
  firmware/joystick/       ESP8266 Arduino project (button, motor, IMU)
  firmware/display/        ESP32-S3 ESP-IDF project (LVGL 8.3)
  tests/                   native simulator and the T1..T29 tests
  tools/rtd.py             build, flash, test, audio and dist wrapper
  tools/run_tests.py       builds and runs the tests with a native g++
  tools/png2lvgl.py        PNG to LVGL 8 C array (RGB565 + alpha)
```

## 測試

`python tools/rtd.py test` 會編譯並執行 PC 上的測試。`tools/run_tests.py` 用 PC 的 g++ 加上 `-std=c++11 -Wall -Wextra -Werror` 編譯 `shared/rtd_core/src` 和 `tests/`，再執行 `.pio_native` 裡的執行檔。macOS 上的 Apple clang 會卡在 `tests/sim.h` 的一個 `-Wunused-private-field` 警告；拿掉 `-Werror` 後 29 個測試全過。

模擬器把真正的遊戲核心接上假的硬體介面：虛擬時鐘精準到微秒；無線電模型能對每條連線設定封包遺失率，會有 0..3 ms 的延遲抖動，還會送出重複封包；另外有四個 `StickLogic`，各配一個照腳本操作的玩家，再加一個 `HostGame` 和一個 `DisplayLink`。

測試一共 29 個。T1 到 T15 測協定和 CRC、正常流程、加入順序和加入時的各種特殊情況、GO 公不公平、搶跑、成績封包遺失、搖桿故障、平手、設定、動作、32-bit 時鐘溢位、OTA 流程和顯示器連線，最後連跑 2000 場做 fuzz 測試。

T16 到 T22 是 code review 抓到問題之後補的迴歸測試：

- 待機指令遺失或主機重開後，搖桿還留著舊座位；
- 開機很久之後的計分；
- 在維護模式裡啟動 OTA；
- 待機提示的間隔；
- 搖晃的起算時間；
- 早於 GO 的按鈕訊號。

T23 測服務選單的封包。T24 到 T27 測 PLACES 計分、加分局、靠加分局逆轉，以及計分設定在比賽開始時固定下來。T28 測各個方向的搖晃都算得到、搖桿靜止時不會誤算，T29 測反應回合的等待倒數。

測試只涵蓋 `rtd_core`，外面那層韌體只確認編譯會過。提交 2.0 那次 commit 時，觸控、OTA、LED 和音效都還沒在實機上跑過；之後的 commit 修了在實機上看到的問題，例如搖晃計數、更新模式自己結束。
