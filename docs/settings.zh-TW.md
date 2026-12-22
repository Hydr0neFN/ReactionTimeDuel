[English](settings.md) · **繁體中文**

# 設定

回到 [README](../README.zh-TW.md)。

所有設定都存在主機的 NVS，namespace 是 `rtd`。顯示器每改一項就送給主機，所以設定值以主機為準。

長按畫面右下角的齒輪 1000 ms 會開啟設定畫面。短按只會跳出提示「HOLD 1 S FOR SETTINGS」，手指按著時齒輪會變橘色。按返回鍵會關閉設定畫面，30 秒沒碰螢幕也會自動關閉。

| 設定 | 畫面標籤 | 範圍 | 預設 | 分頁 |
|------|----------|------|------|------|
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

- 音量 0 是靜音，10 是 1.0 版原本的音量，增益是 `(v/10)^2`。
- 燈環亮度是 `16 x v`。燈條亮度也是 `16 x v`，設 0 會關掉燈條。
- 燈條效果：0 AUTO、1 RAINBOW、2 SPARKLE、3 METEOR、4 CHASE、5 BREATHING、6 FIRE、7 HANZE。
- 模式：0 MIXED、1 只玩 REACTION、2 只玩 SHAKE。
- 計分：0 CLASSIC、1 PLACES。
- 加分局：0 OFF、1 LAST、2 LAST 2。
- 回合數、模式、計分和加分局在比賽開始時就固定下來。音量和亮度一改就生效。
- 顯示器上的回合數按鈕只有 3、5、7、10 四種，主機本身接受 1 到 15。

設定畫面有三個分頁：

- **SOUND & LIGHT**：音量、燈環亮度、燈條亮度、燈條效果。放開音量滑桿時會播一聲測試音。
- **GAME**：回合數、模式、計分、加分局、語音導覽、加入時間、deuce 領先分數。
- **STATUS**：每支搖桿一列，有代表顏色的圓點、ONLINE 或 OFFLINE、版本和 BUZZ 按鈕。這一頁還有主機與顯示器的版本、今日最佳、歷史紀錄和 RESET RECORD、總場數，以及 START NOW、ABORT GAME、RESTORE DEFAULTS、SERVICE MENU。按 SERVICE MENU 會打開服務選單（見[除錯](debug.zh-TW.md)），START / LEAVE UPDATE MODE 和 UPDATE JOYSTICKS 都在它的 UPDATE 頁。

| 控制項 | 動作 | 效果 |
|--------|------|------|
| BUZZ | `ACT_IDENTIFY` | 震動 500 ms，只在 `PH_IDLE` 有效 |
| START NOW | `ACT_START_NOW` | 有 2 位以上玩家時立刻開始 |
| ABORT GAME | `ACT_ABORT_GAME` | 停止音效，所有搖桿回待機，主機回待機 |
| RESET RECORD | `ACT_RESET_BEST` | 清掉今日最佳和歷史紀錄 |
| RESTORE DEFAULTS | `ACT_FACTORY_RESET` | 所有設定回到預設值 |
| START / LEAVE UPDATE MODE（服務選單） | `ACT_MAINTENANCE` | 進入或離開維護模式 |
| UPDATE JOYSTICKS（服務選單） | `ACT_OTA_STICKS` | 無線更新搖桿 |
| 放開音量滑桿 | `ACT_TEST_SOUND` | 音效閒置時播一聲測試音 |

START NOW 要有 `STF_CAN_START` 才能按。UPDATE JOYSTICKS 要有 `STF_UPDATE_AVAILABLE`，意思是主機裡存有搖桿映像檔，而且至少有一支在線的搖桿版本不同。ABORT GAME、RESTORE DEFAULTS、START / LEAVE UPDATE MODE 和 UPDATE JOYSTICKS 會先跳確認。控制項平常跟著主機送來的狀態走；你碰過的控制項在 1000 ms 內不會被蓋掉。
