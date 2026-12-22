**English** · [繁體中文](settings.zh-TW.md)

# Settings

Back to the [README](../README.md).

All settings live on the host in NVS and are stored under the namespace `rtd`. The display sends every change, so the host owns the values.

A long press of 1000 ms on the gear, at the bottom right of the screen, opens the settings. A tap only shows the hint "HOLD 1 S FOR SETTINGS". The gear is orange while a finger is on it. The back button closes the screen, and so does 30 s without a touch.

| Setting | Label | Range | Default | Tab |
|---------|-------|-------|---------|-----|
| `CFG_VOLUME` | Volume | 0..10 | 10 | SOUND & LIGHT |
| `CFG_RING_BRIGHT` | Ring brightness | 1..10 | 3 | SOUND & LIGHT |
| `CFG_STRIP_BRIGHT` | Strip brightness | 0..10 | 5 | SOUND & LIGHT |
| `CFG_STRIP_MODE` | Strip effect | 0..7 | 0 | SOUND & LIGHT |
| `CFG_ROUNDS` | Rounds | 1..15 | 5 | GAME |
| `CFG_GAME_MODE` | Mode | 0..2 | 0 | GAME |
| `CFG_VOICE_GUIDE` | Voice guide | 0..1 | 1 | GAME |
| `CFG_JOIN_TIME` | Join time (s) | 3..10 | 5 | GAME |
| `CFG_DEUCE_LEAD` | Deuce lead | 1..3 | 3 | GAME |
| `CFG_SCORING` | Scoring | 0..1 | 1 | GAME |
| `CFG_BONUS` | Bonus | 0..2 | 1 | GAME |

- Volume 0 is mute. Volume 10 is the baseline (1.0) loudness, and the gain is `(v/10)^2`.
- Ring brightness is `16 x v`. Strip brightness is `16 x v`, and 0 turns the strip off.
- Strip effect: 0 AUTO, 1 RAINBOW, 2 SPARKLE, 3 METEOR, 4 CHASE, 5 BREATHING, 6 FIRE, 7 HANZE.
- Mode: 0 MIXED, 1 REACTION only, 2 SHAKE only.
- Scoring: 0 CLASSIC, 1 PLACES.
- Bonus: 0 OFF, 1 LAST, 2 LAST 2.
- Rounds, mode, scoring and bonus are latched when a game starts. Volume and brightness apply at once.
- The display rounds buttons offer 3, 5, 7 and 10. The host accepts any value from 1 to 15.

The settings screen has three tabs:

- **SOUND & LIGHT**: volume, ring brightness, strip brightness and strip effect. Releasing the volume slider plays the test beep.
- **GAME**: rounds, mode, scoring, bonus, voice guide, join time and deuce lead.
- **STATUS**: one row per stick with a color dot, ONLINE or OFFLINE, version and a BUZZ button. It also shows the host and display versions, the best today, the record with RESET RECORD, the games total, START NOW, ABORT GAME, RESTORE DEFAULTS and SERVICE MENU. SERVICE MENU opens the service menu (see [Debug](debug.md)); its UPDATE page holds START / LEAVE UPDATE MODE and UPDATE JOYSTICKS.

| Control | Action | Effect |
|---------|--------|--------|
| BUZZ | `ACT_IDENTIFY` | 500 ms vibration, `PH_IDLE` only |
| START NOW | `ACT_START_NOW` | start at once with 2 or more players |
| ABORT GAME | `ACT_ABORT_GAME` | stop audio, idle all sticks, go to idle |
| RESET RECORD | `ACT_RESET_BEST` | clear the best today and the record |
| RESTORE DEFAULTS | `ACT_FACTORY_RESET` | all settings back to default |
| START / LEAVE UPDATE MODE (service menu) | `ACT_MAINTENANCE` | enter or leave maintenance mode |
| UPDATE JOYSTICKS (service menu) | `ACT_OTA_STICKS` | update the sticks over the air |
| Volume release | `ACT_TEST_SOUND` | play the beep when audio is idle |

START NOW needs `STF_CAN_START`. UPDATE JOYSTICKS needs `STF_UPDATE_AVAILABLE`, which means the host holds a joystick image and at least one online stick has another version. ABORT GAME, RESTORE DEFAULTS, START / LEAVE UPDATE MODE and UPDATE JOYSTICKS ask for confirmation first. A control follows the snapshot unless you touched it in the last 1000 ms.
