**English** · [繁體中文](debug.zh-TW.md)

# Debug and troubleshooting

Back to the [README](../README.md).

You do not need a USB cable on every device. The joysticks and the display report their health to the host by radio, and the host shows everything on one web page.

## Host Debug Page

1. Join the Wi-Fi network `RTD-Host` with a phone or a laptop.
2. Open `http://<host address>/debug` (`RTD_HOST_IP`, see [DESIGN.md appendix B](DESIGN.md#appendix-b--sharedrtd_coresrcrtdnetconfigh-copy-verbatim)).

The page refreshes every second. It shows:

- Host counters: received frames, dropped frames, bad frames, failed sends per device, the longest loop pass of the last 10 s, free heap and the reset reason.
- One row per device (four joysticks and the display): the time since its last frame and its reported values.
- The event log: phase changes, joins and each game packet. Switch **TRACE** on to see beacons, heartbeats and diagnostics reports too.

| Reported value | Meaning |
|---|---|
| `fw_version`, `reset_reason`, `uptime_min`, `heap_kb` | Firmware, the cause of the last reset, minutes since boot, free heap |
| `rx_drop`, `tx_fail`, `bad_frame` | Radio faults since boot (each stops at 255) |
| `loop_max_ms`, `link_gap_ds` | Longest loop pass and longest gap between host frames (0.1 s units) since the last report |
| `btn_edges`, `btn_drop`, `stick_state`, `mpu_ok` | Joystick only: button presses, lost presses, state, accelerometer answer |
| `shake_count`, `shake_peak_max_dg`, `shake_peak_min_dg`, `shake_peak_avg_dg`, `shake_soft_max_dg` | Joystick only, last shake round, for calibration: counted shakes; highest, lowest and average peak of a counted shake; highest magnitude that stayed below the count threshold. Peaks are in 0.1 g (15 = the 1.5 g threshold) |
| `snap_per_10s`, `touch_ok`, `ota_state`, `screen` | Display only: snapshots in 10 s, touch controller answer, OTA state, phase on screen |

Each device sends one value per second, so a full row needs about 18 s. A joystick reports only while it is idle, not during a round.

## Debug Wi-Fi

The setting `debug_wifi` keeps the access point and the debug page on in every phase. It is on by default in 2.0. Outside maintenance mode the pages are read-only: firmware uploads, the joystick OTA start and the exit command answer `409`.

Switch it with the button on the debug page or with `w` on the serial console. The change takes effect at the next boot. With `debug_wifi` off, the access point starts only in maintenance mode, as before.

## Host Serial Console

Connect only the host by USB at 115200 baud, for example with `python tools/rtd.py monitor`. Each event prints one `[EVT]` line. Keys: `?` help, `s` status, `l` whole event log, `t` trace on/off, `w` debug Wi-Fi on/off.

## Display Panel

Press the link icon on the display for 3 s. A small panel shows the firmware version, the link state, snapshots per 10 s, radio faults, the longest UI pass, free heap and the reset reason. Press 3 s again to hide it.

## Service Menu on the Display

Open the service menu from the settings screen: long press the gear (1 s), open the STATUS tab and press **SERVICE MENU**. In maintenance mode the service screen shows at once. It has four pages:

- **UPDATE**: the access point name, password and URL, the display address, the OTA state and progress, START / LEAVE UPDATE MODE and UPDATE JOYSTICKS.
- **STICKS**: one row per joystick with its colour, link, age, firmware, frames, faults, loop time, link gap, state and sensor.
- **HOST**: the host counters, the access point state, the number of clients and the debug Wi-Fi switch.
- **DISPLAY**: the display's own counters and the host's view of the display.

The debug Wi-Fi switch takes effect at the next boot.

## From a PC

```
python tools/rtd.py debug              # one status report and the event log, saved under logs/
python tools/rtd.py debug --watch 2    # repeat every 2 s
python tools/rtd.py monitor            # host serial console
python tools/rtd.py ports              # list the serial ports
```

The PC must be on the `RTD-Host` network for `debug`.

## Troubleshooting

- **A stick does not join.** Check that the host is in `PH_IDLE` and that the stick has an ID. Flash `stick1`..`stick4` over USB once so the EEPROM record is written.
- **The motor pulses every 2 s and the stick does nothing.** The stick has no valid ID. Its EEPROM record and the MAC table both missed. Flash the stick with one of the four `stickN` environments.
- **The display shows "CONNECTING TO HOST...".** The display has no valid snapshot for 2000 ms. Check the host power, the firmware versions and that both devices use channel 6 with power save off.
- **OTA fails.** Upload an image of the right kind: the host checks `RTDFW|joystick|` or `RTDFW|host|`, and the display checks `RTDFW|display|`. A wrong image is rejected. A stick that cannot join the AP times out after 120 s; use the 5 s recovery at power-on.
- **The build fails in Git Bash.** The PlatformIO ESP32 tools refuse MSYS. Run the command from PowerShell, or use `python tools/rtd.py`, which clears `MSYSTEM`.
- **`lv_conf.h` is not found.** The display project keeps `lv_conf.h` in `firmware/display/lib` and adds `-Ilib` plus `LV_CONF_INCLUDE_SIMPLE`. Build through `firmware/display/platformio.ini` and do not move the file.
- **`pio` is not found.** Install PlatformIO Core and put `pio` on PATH.
- **The tests stop with "no C++ compiler found".** Set `CXX`, or install g++ or clang++. The script also looks for `C:/msys64/mingw64/bin/g++.exe`.
