**English** · [繁體中文](build.zh-TW.md)

# Build, flash and test

Back to the [README](../README.md).

## Prerequisites

- PlatformIO Core, with `pio` on PATH.
- Python 3.
- USB cables for the first flash of every device.
- For the tests: a C++ compiler. `tools/run_tests.py` tries `CXX`, `g++` on PATH, `C:/msys64/mingw64/bin/g++.exe` and then `clang++`.

## Windows: Build ESP32 Targets from PowerShell

On Windows, build the ESP32 targets from PowerShell, not from Git Bash. The PlatformIO ESP32 tools refuse MSYS. `tools/rtd.py` clears `MSYSTEM` before it calls `pio`, so the wrapper also works when you start it from Git Bash.

## The First Flash Is Always USB

The 2.0 partition tables changed on every device. The first 2.0 flash of each device must go over USB:

- host: two 1.25 MB OTA slots and a 1.375 MB SPIFFS (`firmware/host/partitions.csv`);
- display: 8 MB flash with two 3.625 MB OTA slots (`firmware/display/partitions.csv`);
- joystick: two 1 MB OTA slots from `eagle.flash.4m2m.ld`.

After that first USB flash, every device updates over the air. See [OTA update](ota.md).

## VS Code with PlatformIO

The repository root has no `platformio.ini`; each device has its own project under `firmware/`. Open `ReactionTimeDuel.code-workspace` (File > Open Workspace from File). PlatformIO then lists the host, the joystick and the display as three projects. Select the project in the PlatformIO status bar before you build or upload.

## Commands with tools/rtd.py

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

`--port` is optional. Without it PlatformIO picks the port.

## Plain PlatformIO Commands

```
pio run -d firmware/host                  # build the host
pio run -d firmware/host -t upload        # USB flash the host
pio run -d firmware/host -t uploadfs      # USB upload the MP3 file system
pio run -d firmware/display -t upload     # USB flash the display
pio run -d firmware/joystick -e stick1    # build one stick image
pio run -d firmware/joystick -e stick1 -t upload   # USB flash stick 1
pio run -d firmware/joystick -e stick     # the one OTA image
```

## Joysticks

`stick1` .. `stick4` are the USB images. Each one writes its stick ID to EEPROM on the first boot after the flash. `stick` is the single OTA image for all four sticks; it has no ID and reads the ID from EEPROM.

## Host Audio

`python tools/rtd.py audio` uploads the host MP3 file system (24 files). The stored joystick image lives in the host OTA slot that does not run. A host update overwrites it, so update in this order: host, display, joysticks.

## Repository layout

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

## Tests

`python tools/rtd.py test` builds and runs the native test suite. `tools/run_tests.py` compiles `shared/rtd_core/src` and `tests/` with a native g++ using `-std=c++11 -Wall -Wextra -Werror`, then runs the binary from `.pio_native`. Apple clang on macOS stops on one `-Wunused-private-field` warning in `tests/sim.h`; without `-Werror` all 29 tests pass there.

The simulator links the real game core with fake ports: a virtual clock with microsecond event resolution, a radio with per-link loss, 0..3 ms jitter and duplicates, four `StickLogic` instances with scripted players, one `HostGame` and one `DisplayLink`.

The 29 tests cover the protocol and CRC, the happy path, join order and join edge cases, GO fairness, false starts, lost results, stick failures, ties, settings, actions, the 32-bit clock wrap, the OTA sequence, the display link and a 2000-game fuzz run. T16 to T22 are regression tests for defects that a code review found: a stale stick slot after a lost idle command or a host reboot, scoring after a long uptime, OTA from maintenance mode, the idle prompt interval, the shake start time and a button edge before GO. T24 to T27 cover places scoring, the bonus round, a catch-up win through the bonus round and the scoring settings latch. T28 covers shake detection in every direction and at rest, T29 the reaction wait countdown.

The tests cover `rtd_core` only; the firmware around it is checked by the compiler. At the time of the 2.0 commit touch, OTA, LED and audio had not been run on hardware. Later commits fix faults seen on the real case, for example shake counting and update mode ending by itself.
