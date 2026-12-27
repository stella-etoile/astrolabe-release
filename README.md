# Astrolabe

**Astrolabe records your League of Legends and Deadlock games and marks every kill, death and objective on the video, so you can go back and see what happened.**

Clip moments with one key, see how you scored, and look for patterns across all your games. No ads, no account, and your recordings stay on your PC.

**[Download for Windows 10 and 11](https://github.com/stella-etoile/astrolabe-release/releases/latest)** · [Full guide](GUIDE.md)

<p align="center">
<a href="docs/game.png"><img src="docs/game.png" width="90%" alt="A game open in Astrolabe: the video, a timeline of kills, deaths, objectives, structures and score changes under it, and your stats, notes and kill map beside it"></a>
</p>

## What it does

- **Records by itself.** Play as usual, and the game shows up when it's over. Your game, mic, Discord and Spotify can each have their own audio track, with their own volume.
- **Marks the video.** Kills, deaths, objectives and towers are on the timeline. Click one to jump there.
- **Clips while you play.** Press **F8** to save the last 15, 30 or 60 seconds, or **F9** for a screenshot. Drag them straight into Discord.
- **Scores your games** from 0 to 100, and shows what raised or lowered each score.
- **Finds patterns**: where you die, which champions you win on, and how two sets of games compare.
- **Keeps your drive tidy.** Move old games to another drive with rules, and shrink the ones you don't need in full quality.

## A closer look

Click a picture to see it full size.

### Match history

Every game, grouped by play session, with your items, K/D/A, score and a small timeline. Search by champion, item, mode, teammate and more. League games you didn't record are added from your client's match history.

<p align="center">
<a href="docs/matches.png"><img src="docs/matches.png" width="85%" alt="Match history: League and Deadlock games grouped by session, each with its items, K/D/A, kill participation, score, place and timeline"></a>
</p>

### Scoreboard and scores

See every player's build, damage and score. Your own score is broken down into parts like Laning, Team Share, Map Play and Deaths. 50 is an even game, and winning or losing never counts.

<p align="center">
<a href="docs/scoreboard.png"><img src="docs/scoreboard.png" width="58%" align="top" alt="The scoreboard: both teams with each player's place, items, K/D/A, damage and score"></a>
<a href="docs/scores.png"><img src="docs/scores.png" width="24%" align="top" alt="The Scores tab: an Overall score of 81 and what each part added to it"></a>
</p>

### Notes and drawings

Pause and draw on the video, or write notes with times you can click. Send a game or clip as an `.astr` file, and a friend or coach can add their own notes and send it back.

<p align="center">
<a href="docs/drawing.png"><img src="docs/drawing.png" width="75%" alt="Drawing on a paused video with different colors and brush sizes"></a>
</p>

### Analysis

See where you get kills and where you die.

<p align="center">
<a href="docs/analysis-maps.png"><img src="docs/analysis-maps.png" width="90%" alt="Heat maps of your kills and deaths on Summoner's Rift, with the areas they happen in most"></a>
</p>

See how you do on each champion, and when you played and how each session went.

<p align="center">
<a href="docs/analysis-champions-sessions.png"><img src="docs/analysis-champions-sessions.png" width="85%" alt="Your champions with their win rates and averages, and your sessions laid out by day and hour"></a>
</p>

And see what your wins have in common: side, role, time of day, first objectives, who kills you most and more.

<p align="center">
<a href="docs/analysis-win-rates.png"><img src="docs/analysis-win-rates.png" width="85%" alt="Scores by month, weekday and hour, and win rates by side, role, game of the session, first objectives and lanes"></a>
</p>

**Compare** puts two sets of games side by side, like two champions or two builds.

<p align="center">
<a href="docs/compare.png"><img src="docs/compare.png" width="60%" alt="Compare: win rate, K/D/A, CS, score and more for two sets of games"></a>
</p>

### Deadlock

Deadlock matches get their own scoreboard, with builds, souls, confirms and denies, damage and the order you bought items in. Scores are made for Deadlock too: Objectives, Damage, Souls, Laning and Deaths.

<p align="center">
<a href="docs/deadlock-scoreboard.png"><img src="docs/deadlock-scoreboard.png" width="58%" align="top" alt="A Deadlock scoreboard: each player's items, K/D/A, souls, confirms, damage and score, with a build order opened up"></a>
<a href="docs/deadlock-scores.png"><img src="docs/deadlock-scores.png" width="30%" align="top" alt="Deadlock scores: Overall, Objectives, Damage, Souls, Laning and Deaths, and what changed each one"></a>
</p>

Analysis works for Deadlock as well, with its own map, heroes, lanes, Guardians, Walkers and Mid-Boss.

<p align="center">
<a href="docs/deadlock-maps-heroes.png"><img src="docs/deadlock-maps-heroes.png" width="85%" alt="Heat maps of kills and deaths on the Deadlock map, and your heroes with their win rates"></a>
</p>

<p align="center">
<a href="docs/deadlock-sessions.png"><img src="docs/deadlock-sessions.png" width="45%" align="top" alt="Deadlock sessions laid out by day and hour"></a>
<a href="docs/deadlock-win-rates.png"><img src="docs/deadlock-win-rates.png" width="45%" align="top" alt="Deadlock win rates by patron, lane, mode, first objectives and more"></a>
</p>

### Archive

Give a folder rules, like a mode, a teammate or games older than 60 days, and games move there by themselves. They still play from Match history. A folder can shrink its videos too, and it tells you about how much space you'll save first.

<p align="center">
<a href="docs/archive.png"><img src="docs/archive.png" width="62%" align="top" alt="Archive: your games, folders with rules, a preview and the queue of videos to shrink"></a>
<a href="docs/archive-shrink.png"><img src="docs/archive-shrink.png" width="33%" align="top" alt="A folder's rules and its choices for shrinking videos"></a>
</p>

### Settings

Pick your quality, sounds and clip keys once for every game, or give each game its own.

<p align="center">
<a href="docs/settings.png"><img src="docs/settings.png" width="75%" alt="Settings: sections in a list at the left, with the recordings folder and storage limit open"></a>
</p>

## Install

1. Download `Astrolabe-<version>.zip` from the [latest release](https://github.com/stella-etoile/astrolabe-release/releases/latest) and unzip it.
2. Open the `Astrolabe` folder and double-click **Astrolabe.exe**.
3. If Windows says **"Windows protected your PC"**, click **More info → Run anyway**. Astrolabe isn't signed with a paid certificate, so Windows doesn't recognize it.
4. Pick the games you play, check the rest of the setup screen and press **Start recording**.

Setup checks that recording works on your PC, and offers to install [FFmpeg](https://ffmpeg.org) if you need it. You don't need administrator rights. After that, Astrolabe updates itself.

**Before your first game**, set League to **Borderless** or **Windowed** (League's settings → Video → Window Mode). Exclusive fullscreen can record a black screen.

### What you need

- **Windows 10 or 11.** Separate tracks for the game, Discord and Spotify need Windows 11. On Windows 10, record **System** instead, which is everything you hear.
- **A graphics card from the last few years** (NVIDIA, AMD or Intel) is best, so recording barely affects your FPS. Without one, Astrolabe uses your processor.
- **Some drive space.** Settings shows about how big a 30-minute game will be, and you can set a storage limit.

## Deadlock and other games

- **Deadlock**: pick it in the setup, or turn it on later in **Settings → Deadlock**. Astrolabe walks you through what to turn on in Steam.
- **Only want Deadlock?** Turn off **Settings → League of Legends → Record League of Legends**.
- **Anything else**: add it in **Settings → Other games**. You get the video, sound, notes, drawings and clips, without stats.

Already have League recordings from Medal, Ascent, Microlab or OBS? [You can import them](GUIDE.md#using-it).

## Privacy

Astrolabe never uploads your recordings, clips, stats or notes. It goes online only for:

- **updates**. After one, it reports the new version number, and nothing about you or your PC;
- **champion, item and augment pictures**;
- **Deadlock match details** from [deadlock-api.com](https://deadlock-api.com), if you record Deadlock. This sends your Steam account number, your match IDs and the account numbers of the players in them. You can turn it off;
- **things you start yourself**: sending feedback, importing recordings or installing FFmpeg.

Astrolabe doesn't change the game's files or read its memory. It records the game's window like OBS does, and reads what the game and its client make available to apps on your PC. [More about privacy](GUIDE.md#privacy)

## Help

- **The video is black**: set League to Borderless or Windowed.
- **A sound is missing**: open the source in **Settings → Audio** and press **Test**.
- **Can't find a setting**: type its name in **Search settings**.
- **Something else**: send a bug report from **Settings → Feedback and help**, and tick **Attach my logs**.

There's more in the [troubleshooting guide](GUIDE.md#troubleshooting).

**To uninstall**, run **Uninstall Astrolabe.cmd** in `%LOCALAPPDATA%\Programs\Astrolabe`. Your recordings and settings stay.

---

Astrolabe isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

Astrolabe isn't affiliated with Valve. Deadlock and Steam are trademarks of Valve Corporation.
