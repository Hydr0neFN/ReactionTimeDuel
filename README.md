**English** · [繁體中文](README.zh-TW.md)

# Reaction Time Duel

Four grip-shaped sticks, five LED rings and a touch screen in an aluminium case. When the rings turn yellow, press; the fastest wins the round. Or shake your stick until the count is full. Up to 4 players. The project was picked for the Hanze Open Day showcase (yipee).

<img width="480" alt="The open case: five lit LED rings and the idle screen in the lid, four joysticks in foam below" src="docs/img/case.jpg" />

## A round

The host takes turns between two games by default. You can also lock it to one of them.

- **Reaction.** The centre ring counts down in 4 stages of random length and is empty exactly at GO, after 3, 5 or 7 s. Press too early and you are penalised.
- **Shake.** After 3-2-1, shake in any direction to the target (10, 15 or 20). First one there wins.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Idle
    Idle --> Join : a stick presses
    Join --> Announce : 2 to 4 players
    Announce --> Countdown : shake round
    Announce --> Wait : reaction round
    Countdown --> Shake
    Wait --> GO : 3, 5 or 7 s
    Shake --> Results
    GO --> Results
    Results --> Announce : next round
    Results --> Final : last round
    Final --> Idle
```

Joining, ties and scoring are in [Game rules](docs/game.md).

## A lost radio frame must not cost you the round

The sticks talk to the host over ESP-NOW, and frames get lost. If stick B only hears GO on a retry, starting its clock at that moment would be wrong. So every retry carries its own age, and the stick subtracts it.

```mermaid
sequenceDiagram
    participant H as Host
    participant A as Stick A
    participant B as Stick B
    Note over H: t0 = the GO instant
    H->>A: GO broadcast, age 0
    H--xB: same broadcast, lost
    H->>A: GO unicast, age = now - t0
    A-->>H: ACK
    H->>B: GO unicast, age = now - t0
    B-->>H: ACK
    Note over B: go_time = receive time - age
    A->>H: my time in ms
    B->>H: my time in ms
```

The button rules and the frame format are in [Protocol](docs/protocol.md).

## Counting a shake took three tries

- The first version added the three accelerometer axes together at ±2 g. A single axis clipped, so a shake along one axis never counted, and axes with opposite signs cancelled.
- V4.0.3 went to ±8 g with gravity removed per axis and counted each rise over 1.5 g. Real hands often did not drop back far enough between the two halves of a shake, so two merged into one.
- V4.0.4 counts a reversal of direction above 1.5 g.

One point on the counter is three reversals: a target of 10 is 15 back-and-forth shakes.

## In the case

```mermaid
flowchart TD
    H["Host: ESP32<br/>game, LEDs, audio, settings"]
    H <-->|"ESP-NOW, ch 6"| S["4 sticks: ESP8266<br/>button, MPU-6050, motor"]
    H <-->|"ESP-NOW"| D["Display: ESP32-S3<br/>800x480 touch"]
    H --> L["5 rings of 12 LEDs<br/>+ 89-LED strip"]
    P["Phone or laptop"] -.->|"Wi-Fi: debug page and OTA"| H
```

The game logic is plain C++11 in `shared/rtd_core`, so the firmware and the PC tests compile the same sources. All three devices update over the air, with the host as the hub. Pins, stick colours and board names are in [Hardware](docs/hardware.md).

<img width="600" alt="The first version of the case on a lab bench, showing the React Mode screen" src="docs/img/case-v1-bench.jpg" />

*The first version on the bench, before the 2.0 screens.*

## Build and test

You need PlatformIO Core, Python 3 and USB cables. The first flash of every device must go over USB, because 2.0 changed the partition tables. On Windows, build the ESP32 targets from PowerShell or through `tools/rtd.py`.

```bash
python tools/rtd.py build                    # host, display and stick image
python tools/rtd.py flash host --port COM5   # also: display, stick1 .. stick4
python tools/rtd.py audio --port COM5        # the host's MP3 files
python tools/rtd.py test                     # game core tests on the PC
```

The simulator drives the real game core with a virtual clock and a lossy radio: 29 tests, 723,242 checks, including 2000 fuzzed games. It does not test touch, LEDs, audio or OTA. [Build, flash and test](docs/build.md) has the full commands and the macOS compiler caveat.

## Before a public event

The repository holds only a placeholder password for the `RTD-Host` access point, and `debug_wifi` is on by default, so that access point is up all the time.

1. Put `#define RTD_AP_PASS "your-password"` (8 characters or more) in `shared/rtd_core/src/RtdSecrets.h`, which git ignores, and reflash all devices.
2. Switch `debug_wifi` off on the debug page. The access point then starts only in maintenance mode.

## Documentation

- [Game rules](docs/game.md): phases, joining, ties, scoring.
- [Settings](docs/settings.md): everything on the touch screen.
- [OTA update](docs/ota.md): sticks, host, display, stick recovery.
- [Debug and troubleshooting](docs/debug.md).
- [Protocol and fair timing](docs/protocol.md).
- [DESIGN.md](docs/DESIGN.md): the normative design.

## Credits and License

Made with love by:

- **Dogari A.** ([@ihoneypot](https://github.com/ihoneypot)): suitcase build, the PCBs and wiring inside the case, the V1 display code, and merging the ideas into one design.
- **Juan Y.** ([@Hydr0neFN](https://github.com/Hydr0neFN)): firmware, protocol, game logic and the 2.0 rework.

MIT License

The Hanze logo is property of Hanze University of Applied Sciences. The file comes from Wikimedia Commons under CC BY-SA 2.5 and is used for the open-day showcase.

The display font is Montserrat, under the SIL Open Font License 1.1 (see `firmware/display/assets/fonts/OFL.txt`).

Libraries: LVGL 8.3.11, ESP8266Audio 1.9.7 and NeoPixelBus ^2.8.3.
