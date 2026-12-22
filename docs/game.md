**English** · [繁體中文](game.zh-TW.md)

# Game rules

Back to the [README](../README.md).

## Game modes

## Reaction Mode
Every player ring shows its player colour. The centre ring counts down in 4 stages (12, 9, 6, 3 lit LEDs) at uneven random intervals and is empty exactly at GO, so it shows that GO is coming but not when. When the rings turn yellow, press your button. The fastest reaction time wins the round. Press too early and you get a penalty.

## Shake Mode
After a 3-2-1 countdown, shake your joystick in any direction to reach the target count (10, 15 or 20 shakes). A center ring countdown shows the remaining time. The first to finish wins.

In Mixed mode (the default) the host alternates Reaction and Shake, starting with Reaction. Reaction only and Shake only are also available in the settings.

## Game flow

The host runs ten phases. The phase is part of every state packet ([DESIGN.md](DESIGN.md) 5.1).

1. **Idle.** The host waits for a player. It plays "press to join" on entry and then every 45 s, only when the voice guide is on.
2. **Join.** The prompted slot is always the lowest free slot. Any stick without a slot that presses claims the prompted slot at once, so two presses in the same millisecond get two slots. Each prompt lasts `CFG_JOIN_TIME` seconds. When a prompt times out with 2 or more players, the game starts (START NOW on the display starts it sooner); 4 players start at once; a single player goes back to idle after 3 timeouts.
3. **Announce.** The host plays the mode, the shake target and, the first time in a game, the long instructions when the voice guide is on.
4. **Countdown.** Shake rounds count 3-2-1 with audio, ring flash and a vibration tick. Reaction rounds skip the countdown and wait a random 3, 5 or 7 s; the centre ring counts down in 4 stages of random length and empties at GO.
5. **Play.** Reaction: the rings freeze to yellow at GO. Shake: race to the target count. A stick reports progress milestones, so the rings show live progress.
6. **Results.** The centre ring counts down the hard limit of the round: 3000 ms after GO in a reaction round, 15000 ms in a shake round. A player with no result at the limit gets a penalty. Times show first, then the winner and the scores.
7. **Final.** After the last round the host announces the final winner.
8. **Ties.** Two players share the top score: only those two play a deuce, and a lead of `CFG_DEUCE_LEAD` wins. Three or four players share the top score: sudden death, and the first round with a winner ends the game. Sticks that are out get `CMD_IDLE`.
9. **Scoring.** CLASSIC gives the round winner 1 point. PLACES: you get one point for every player you beat. You beat a player when that player has no valid time or a slower time; two players with the same time do not beat each other. The bonus round doubles every point: LAST makes the last round a bonus round, LAST 2 makes the last two rounds bonus rounds. LAST needs at least 2 rounds and LAST 2 needs at least 3 rounds. A deuce or sudden-death round always scores the classic way.
10. **Nobody there.** Two rounds in a row without a winner send the host back to idle.
