**English** · [繁體中文](ota.zh-TW.md)

# OTA update

Back to the [README](../README.md).

After the first USB flash, every device updates over the air with the host as the hub. The host serves the images and the web page from its own access point.

## Maintenance Mode

1. Make sure the game is idle. The host enters maintenance mode only from `PH_IDLE`.
2. Hold the host BOOT button (GPIO0) for 3 s, or press START UPDATE MODE in the service menu of the display (settings, STATUS tab, SERVICE MENU).
3. Join the Wi-Fi access point `RTD-Host`.
4. Open the host's page in a browser: `http://<host address>`. The address is the ESP32 soft-AP default, `RTD_HOST_IP` in [DESIGN.md appendix B](DESIGN.md#appendix-b--sharedrtd_coresrcrtdnetconfigh-copy-verbatim).

The AP password is `RTD_AP_PASS`. The repository holds only a placeholder: put `#define RTD_AP_PASS "your-password"` (8 characters or more) in `shared/rtd_core/src/RtdSecrets.h`, which git ignores, and build all devices with it. ESP-NOW keeps running on channel 6, so the sticks and the display stay reachable. UPDATE JOYSTICKS aborts a running game and then enters maintenance mode. To leave, press "Exit update mode" on the page or press LEAVE UPDATE MODE on the display. The host reboots. BOOT does not leave update mode: GPIO0 also sits on the USB-serial reset circuit, and a serial tool can hold it LOW.

## Joysticks (through the Host)

1. Run `python tools/rtd.py dist` on the PC. It writes `dist/host.bin`, `dist/joystick.bin` and `dist/display.bin`.
2. Enter maintenance mode and open the page.
3. Upload `dist/joystick.bin` under "Joystick firmware". The host replaces the old image and shows the stored version.
4. Press "Update joysticks now" on the page, or UPDATE JOYSTICKS on the display.
5. Wait. The host sends `CMD_OTA_BEGIN` to each online stick with another version, in ID order.
6. Watch the progress on the page or on the display. The stick joins the AP, downloads `/fw/joystick.bin` from the host and reboots.
7. Check the result. A stick that does not report back within 120 s counts as failed and the next stick starts.

Each stick keeps its ID: the OTA image reads the ID from EEPROM. A stick that already has the image version answers `OTA_ST_UPTODATE` and is skipped.

## Host

1. Enter maintenance mode and open the page.
2. Upload `dist/host.bin` under "Host firmware".
3. Wait. The host writes the inactive OTA slot, scans for the `RTDFW|host|` marker and reboots.

## Display

1. Keep the host in maintenance mode. The display joins the AP as a station and shows the service menu with "Update mode: ON".
2. Check the display address on the page or on the UPDATE page of the service menu.
3. Upload `dist/display.bin` under "Display firmware". The browser sends the file to the display at `POST /update`.
4. Wait for "ok". The display scans for the `RTDFW|display|` marker, sets the new boot partition and reboots.

The display marks the new application valid 10 s after the UI is up. Without that mark the bootloader rolls back.

## From the Command Line

The PC needs no manual address: join the Wi-Fi `RTD-Host` and the host gives the PC an address. The host must be in maintenance mode. The tool reads the display address from the host.

```bash
python tools/rtd.py ota display     # dist/display.bin -> display, the display restarts
python tools/rtd.py ota sticks      # dist/joystick.bin -> host, then the host updates each online stick
python tools/rtd.py ota host        # dist/host.bin -> host, the host restarts and enters maintenance mode again
```

After a host update the host restarts and enters maintenance mode again by itself. Update the host before the joysticks: a host update erases the stored joystick image. The host reads a stored joystick image back and rejects it when size or MD5 differ. PlatformIO has the same step as the target `ota`, which builds the image first (in VS Code: Project Tasks, Custom, "OTA upload"):

```bash
pio run -d firmware/display -t ota
pio run -d firmware/joystick -e stick -t ota
pio run -d firmware/host -t ota
```

## Joystick Recovery

Use this when a stick has no working firmware or cannot join:

1. Power the stick off.
2. Hold the stick button and power it on.
3. Keep the button held for 5 s. The stick goes straight to the OTA download and retries the AP for 60 s.

## Before a Public Event

Set `RTD_AP_PASS` in `shared/rtd_core/src/RtdSecrets.h` (git ignores this file). The repository value is a placeholder. Reflash the host, the joysticks and the display after the change.

Switch `debug_wifi` off (see [Debug](debug.md)). Then the access point is on only in maintenance mode.
