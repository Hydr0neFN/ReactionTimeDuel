**English** · [繁體中文](hardware.zh-TW.md)

# Hardware and pins

Back to the [README](../README.md).

Three device types, one repository.

| Device | Board | Qty | Role |
|--------|-------|-----|------|
| Host | ESP32 DevKit-C | 1 | Game, LEDs, audio, settings, OTA hub |
| Joystick | ESP8266 ESP-12F | up to 4 | Button, MPU-6050, vibration motor |
| Display | ESP32-S3 Waveshare 800x480 | 1 | Game screen and settings |

The host has 5 NeoPixel rings of 12 LEDs (60 in total) for the players and one 89-LED WS2812B ambient strip.

## Joystick Colors

Each physical stick has a fixed ID and a fixed color. The ID is written to EEPROM by the first USB flash of that stick.

| ID | Color | Default MAC | USB environment |
|----|-------|-------------|-----------------|
| 1 | white | BC:FF:4D:F9:F3:91 | `stick1` |
| 2 | blue | BC:FF:4D:F9:AE:29 | `stick2` |
| 3 | red | BC:FF:4D:F9:AC:42 | `stick3` |
| 4 | yellow | BC:FF:4D:F9:BE:62 | `stick4` |

## Host Pins (ESP32)

| Pin | Function |
|-----|----------|
| GPIO4 | NeoPixel ring data (5 rings, 60 LEDs) |
| GPIO16 | WS2812B ambient strip data (89 LEDs) |
| GPIO25 | I2S DOUT (audio data) |
| GPIO26 | I2S BCLK (bit clock) |
| GPIO27 | I2S LRC (word select) |
| GPIO33 | Amplifier GAIN, driven LOW for maximum gain |
| GPIO0 | BOOT button, held 3 s enters maintenance mode |

Volume is set in software by the MP3 decoder gain ([DESIGN.md](DESIGN.md) 8).

## Joystick Pins (ESP8266)

| Pin | Function |
|-----|----------|
| GPIO14 | Button input, active LOW, internal pull-up |
| GPIO12 | Vibration motor output |
| GPIO4 | MPU-6050 SDA (I2C) |
| GPIO5 | MPU-6050 SCL (I2C, 400 kHz) |

## Display Pins

The RGB panel pins come from the Waveshare board. The touch controller is a GT911 on I2C0:

| Pin | Function |
|-----|----------|
| GPIO8 | GT911 SDA |
| GPIO9 | GT911 SCL (400 kHz) |
| GPIO4 | GT911 INT (the reset line is on the CH422G expander) |
