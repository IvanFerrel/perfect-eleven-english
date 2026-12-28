# Jikkyou World Soccer: Perfect Eleven (SNES) – English translation

> [!WARNING]
> **Don't load save states made with the Japanese game or with an older patch.** Start the game from power on.
> Battery saves (.srm) made with an earlier version of this patch are fine.

Fan patch that translates **Jikkyou World Soccer: Perfect Eleven** (Konami, 1994, Super Famicom) into American
English, with **subtitles for the Japanese announcer**.

| Intro | Title |
|---|---|
| ![Dedicated to all soccer fans.](screenshots/17_intro.png) | ![Title](screenshots/01_title.png) |

## Features

- Menus, messages, team descriptions, training briefings, controls help and the name editor are in English.
- All 375 player names, the team names, title logo, cup bracket and referee names are in English.
- **Small English subtitles for the announcer**, drawn by the game itself: coin toss, plays, goals, fouls and cards,
  penalties, score and time, team names, and the 73 players he can name. No special emulator is needed.

Note: the voices are still in Japanese.

## The subtitles in action

| Goal | Shot |
|---|---|
| ![Carlos! Hat trick!](screenshots/12_hat_trick.png) | ![Santato! He shoots!](screenshots/11_shot.png) |
| **Coin toss** | **In play** |
| ![And what do you know, snow!](screenshots/18_sub_snow.png) | ![He gets past!](screenshots/19_sub_play.png) |
| **Celebration** | **Penalties** |
| ![They're jumping for joy!](screenshots/20_sub_joy.png) | ![Sudden death!](screenshots/22_sub_penalties.png) |

## Quality of life

Small extras that the original game does not have:

- **Subtitles ON/OFF**: SUBTITLES in OPTIONS, or SUBS in SOUND before a match. The battery save remembers your choice.
- **Secret codes are saved**: enter each one only once. In the original they are lost when you turn the console off.
- **A message on the title screen** says which code went in.
- **Top condition can be turned off** by entering its code again.
- **ALL STARS for good**: reaching the Special Game in the World Series unlocks the team, with no code.
- **World Series standings** with full team names, 6 teams a page over 4 pages.
- **The tactic in use on screen** (v1.9.1): after you press L, ALL ATTACK, ALL DEFEND, COUNTER or OFFSIDE shows in yellow
  over your player's name until it runs out.

| Subtitles in OPTIONS | Subtitles in SOUND |
|---|---|
| ![Options](screenshots/04_options.png) | ![Sound menu](screenshots/13_sound_menu.png) |
| **Tactic in use** | |
| ![All Attack label](screenshots/23_tactic_label.png) | |

## Konami's bugs, fixed

### Asian League ending

The original game has a bug in the Asian League ending. A secret code lets any team play the league, but the ending
picture only has colors for the six Asian teams. Win with any other team and the players come out with wrong colors, such
as yellow skin and red hair. Since v1.9.1 this patch fixes it: the players wear your team's colors, whatever team you
win with.

| Original Japanese game, winning as Mexico | This patch, winning as Mexico |
|---|---|
| ![Wrong colors in the original](screenshots/25_league_ending_original.png) | ![Mexico's colors](screenshots/24_league_ending.png) |

### Raining kana (v1.9.2)

In the original game, if you finish a match, pick RAIN in STADIUM and start another one, the raindrops are not loaded for
the coin toss: Japanese characters (kana) rain all over the field instead. Now it rains as it should.

| Original Japanese game | This patch |
|---|---|
| ![Kana raining at the coin toss in the original](screenshots/26_rain_toss_original.png) | ![Rain at the coin toss](screenshots/27_rain_toss.png) |

### A line at the top after a goal (v1.9.2)

When the score slides off the screen after a goal, the original game leaves a thin gray line at the top for a moment.
Now it is gone.

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder. No game is provided.

1. You need `Jikkyou World Soccer - Perfect Eleven (Japan) (Rev 1).sfc` (No-Intro, no copier header).
2. Apply `perfect11_en_v1.9.2.bps` with Floating IPS (flips), beat or Rom Patcher JS. Always patch the original Japanese
   ROM, not one already patched.
3. Use an accurate emulator, such as Mesen or bsnes.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese, Rev 1) | 2,097,152 | 16D71685 | b24eed23afede94fc1ecaced9f5b9b36 | 533fc018b897149f0b03d34646bfc9b9087380eb |
| After (English) | 4,194,304 | ED5DF56E | d09b9211ca6feab53a795df5b676d496 | 9a80197833534db3195cce5dbd49b1d15bf4ab0e |

If your patched ROM has a new file name, rename the .srm to match it. Battery saves from the Japanese game load, but the
player names saved there show wrongly.

## Secret codes

Both codes are the original game's own. Enter them with **controller 2** on the title screen, before pressing Start. You
have about 8 seconds; after a wrong button, begin the code again. A small message and the announcer's voice confirm it.
This patch remembers them, so you enter each one only once.

| Code (controller 2) | Effect |
|---|---|
| B, B, X, X, A, Y, A, Y, Right, Left, X | ALL STARS can be picked in Open Game and P.K., and the Asian League lets you pick any team |
| Up, Up, Down, Down, Left, Right, Left, Right, B, A | Open Game only: every player on both teams is in top condition. Enter it again to turn it off |

| ALL STARS | Top condition | All smiling faces in LINEUP |
|---|---|---|
| ![All Stars unlocked](screenshots/14_code_all_stars.png) | ![Top condition on](screenshots/15_code_condition.png) | ![Lineup](screenshots/16_lineup.png) |

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- The subtitles come from an automatic transcription of the voices. A few sounds that could not be made out have none.
- If you rename a player the announcer can name, he no longer says that name, as in the original game.
- Some labels on in-match screens are short forms (W/L/T, PTS +/-).

## How it was made

* The texts were taken out of the game, translated and put back, with new letters. The title and the pictures with words
  were drawn again in English.
* The subtitles are a new small program inside the game. It knows which phrase the announcer is saying and draws the line.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No Japanese speaker
  has checked the translation, so there may be mistakes. If you find one, please open an [issue](../../issues) with a
  screenshot.
* Tested in Mesen and in the Mesen-S core of RetroArch.

## More screenshots

| | |
|---|---|
| ![Menu](screenshots/02_menu.png) | ![Team select](screenshots/03_team.png) |
| ![Replay](screenshots/21_sub_replay.png) | ![Tactics](screenshots/05_tactics.png) |
| ![Name editor](screenshots/06_names.png) | ![World Series standings](screenshots/07_standings.png) |
| ![Cup bracket](screenshots/08_bracket.png) | ![Training](screenshots/09_training.png) |

The original Japanese title screen:

![Japanese title](screenshots/00_title_japanese.png)

## Credits

- **Ivan Ferrel**: idea, direction and playtesting.
- Made with the help of AI (Claude, by Anthropic): translation, hacking and tools.

## Legal

Unofficial, free, non-commercial fan patch, not affiliated with Konami. Jikkyou World Soccer: Perfect Eleven is (c)
Konami. The game is not included: you need your own copy. Please don't sell this patch and don't share patched ROMs.
