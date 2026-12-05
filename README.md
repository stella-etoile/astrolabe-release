# Astrolabe

Astrolabe records your League of Legends games and turns each one into a reviewable VOD. Every kill, death, objective and tower is marked on the timeline, you can clip moments with one key, and your stats add up across games so you can see what's working.

**No ads, no account, nothing uploaded.** Unlike tools such as Medal, whose free version shows ads, Astrolabe has none, and your recordings, clips and stats never leave your PC. It only goes online to check for updates, to download champion, item and augment pictures from Riot's and CommunityDragon's public game data, and to send feedback when you press send.

**[Download the latest version](https://github.com/stella-etoile/astrolabe-release/releases/latest)**

<p align="center">
<a href="docs/game.png"><img src="docs/game.png" width="80%" alt="Watching a game in Astrolabe: the recording with the drawing tools open, a timeline of kills, deaths, objectives and structures, and your stats, notes and kill map beside it"></a>
</p>

## What it does

- **Records every game automatically** while the League client is open: video, plus separate audio tracks for the game, your mic, Discord and Spotify, each with its own volume when you watch it back.
- **A timeline of the game**: kills, deaths, objectives and structures as markers you can turn on and off. Click one to jump just before it happened.
- **Clips and screenshots while you play**: press **F8** to keep the last 15, 30 or 60 seconds, or **F9** to save the frame on screen. Both keys can be changed, and still work in League as normal.
- **Match history** grouped by play session, with K/D/A, CS, items, runes, build order, LP gained or lost in ranked, and every player's scoreboard.
- **Analysis** across your games: win rate by champion, role and side; where you die and who kills you most; gold and XP lead at 15; win rates by first blood, first tower and first dragon; Arena places and your best augments.
- **Notes and drawings on the video**, with times you can click to jump back to that moment.
- **Sharing**: send a game or clip as an `.astr` file to a friend or coach. They open it in Astrolabe, can add their own notes, and send them back.
- **Queue helper** (optional): auto-accept, auto-ban and auto-pick in champion select.

Games you play while Astrolabe isn't recording still show up in the match history from the League client's own record, just without video.

## A Peek Into Astrolabe

Click a picture to see it full size.

### Match history

Every game, grouped by play session, with its result, K/D/A, CS, vision, length and a strip of what happened when:

<p align="center">
<a href="docs/matches.png"><img src="docs/matches.png" width="65%" alt="Match history: games grouped by play session, with mode, result, K/D/A, CS, vision, length and each game&#x27;s events"></a>
</p>

### Scoreboard

Next to each game's video: every player's K/D/A, CS, spells, runes and items, plus their augments in Arena and ARAM: Mayhem. Click a player to see their build order; hover an item or augment for its name.

<p align="center">
<a href="docs/scoreboard.png"><img src="docs/scoreboard.png" width="320" alt="The game view&#x27;s scoreboard in ARAM: Mayhem: each player&#x27;s K/D/A, CS, items and augments, with three players&#x27; build orders open"></a>
</p>

### Analysis

Your averages over any period, game type, role or champion. Each game type gets the cards that fit it; Arena, for one, shows your places and augments.

#### Summoner's Rift

Where your kills and deaths happen, when you die and who kills you most, your win rate by side, role, game of the session and first objectives, and every session and champion with gold and XP lead at 15 minutes:

<p align="center">
<a href="docs/analysis-maps.png"><img src="docs/analysis-maps.png" width="32%" align="top" alt="Analysis: win rate, LP, KDA, kill participation, CS and vision at the top, then maps of your kills and deaths"></a>
<a href="docs/analysis-win-rates.png"><img src="docs/analysis-win-rates.png" width="32%" align="top" alt="Analysis: deaths by game time, killed most by, win rate by side, role and game of the session, and win rates by first blood, tower, dragon and lane"></a>
<a href="docs/analysis-sessions-champions.png"><img src="docs/analysis-sessions-champions.png" width="32%" align="top" alt="Analysis: the sessions table and the champions table"></a>
</p>

#### ARAM and ARAM: Mayhem

Kills and deaths on the Howling Abyss, your win rate by first tower and first inhibitor, and your best prismatic, gold and silver augments:

<p align="center">
<a href="docs/analysis-aram-maps.png"><img src="docs/analysis-aram-maps.png" width="32%" align="top" alt="Analysis for ARAM: maps of kills and deaths on the Howling Abyss"></a>
<a href="docs/analysis-aram-augments.png"><img src="docs/analysis-aram-augments.png" width="32%" align="top" alt="Analysis for ARAM: win rates by first tower and first inhibitor, and your top prismatic, gold and silver augments"></a>
</p>

### Files

Every clip and screenshot you've taken, with the game it's from:

<p align="center">
<a href="docs/files-clips.png"><img src="docs/files-clips.png" width="54%" alt="Files: clips"></a>
<a href="docs/files-screenshots.png"><img src="docs/files-screenshots.png" width="36%" alt="Files: screenshots"></a>
</p>

### Queue

Auto-accept the match, ban on your turn, and hover or lock in your pick, with up to three choices for each:

<p align="center">
<a href="docs/queue.png"><img src="docs/queue.png" width="55%" alt="Queue: auto-accept, auto-ban and auto-pick"></a>
</p>

### Feedback

Send an idea or a bug report straight to the developer:

<p align="center">
<a href="docs/feedback.png"><img src="docs/feedback.png" width="55%" alt="Feedback: feedback and ideas, or a bug report"></a>
</p>

## What you need

- **Windows 10 or 11.** Separate audio tracks for the game, Discord and Spotify need **Windows 11**; on Windows 10, use **System sound** for those tracks instead (it records everything your PC plays).
- **League set to Borderless or Windowed** (League's settings → Video → Window Mode). Exclusive fullscreen can record a black screen.
- **A graphics card from the last few years is recommended** (NVIDIA, AMD or Intel): Astrolabe records with its video encoder, so recording barely affects your FPS. Without one it records on the CPU.
- **Disk space**: Settings shows how big a 30-minute game will be with your settings, and a storage limit keeps the recordings folder under the size you choose by removing the oldest videos (their stats stay).

## Install

1. **Download** `Astrolabe-<version>.zip` from the [latest release](https://github.com/stella-etoile/astrolabe-release/releases/latest) (under *Assets*).
2. **Unzip it** anywhere (your Downloads folder is fine). Right-click → *Extract All…*
3. **Open the `Astrolabe` folder and double-click `Install Astrolabe.cmd`.** It doesn't need administrator rights.
4. If Windows says **"Windows protected your PC"**, click **More info → Run anyway**. Astrolabe isn't signed with a paid certificate, so Windows warns about it the first time.

The installer:

- puts Astrolabe in `%LOCALAPPDATA%\Programs\Astrolabe`;
- installs **FFmpeg** (the recording engine) if you don't have a recent enough one, using Windows' own package manager when it can;
- adds Start menu and desktop shortcuts;
- checks that recording will work on your PC, then opens Astrolabe.

You can delete the unzipped folder afterwards.

### First-time setup

In Astrolabe, open **Settings**:

1. **Recordings folder**: where videos go. Pick a drive with room to spare.
2. **Audio tracks**: choose your microphone and which apps to record, then press **Test** next to each one to check it picks up sound.
3. **Record these modes**: turn off any modes you don't want recorded (they still show up in the match history).

<p align="center">
<a href="docs/settings-recordings-video.png"><img src="docs/settings-recordings-video.png" width="45%" alt="Settings: recordings folder, modes to record, storage limit and video quality"></a>
<a href="docs/settings-audio-keys-app.png"><img src="docs/settings-audio-keys-app.png" width="45%" alt="Settings: audio tracks, kill positions, clip and screenshot keys, and app options"></a>
</p>

Open the League client and play: the status in the top bar shows **Watching for games**, then **Recording** during a game.

## Using it

- **After a game**, it appears at the top of **Matches**. Click it to watch.
- **In the game view**: Space plays and pauses, ← / → skip 5 seconds, J / L jump to the previous or next marker, and I / O set the start and end of a clip. Press **D** to pause and draw on the frame.
- **Clips and screenshots** you take are listed under **Files**, where you can trim them.
- **Closing the window** keeps Astrolabe running in the tray (by the clock), so it keeps recording. Right-click the tray icon to quit. Settings → App can start it with Windows.

## Updates

Astrolabe updates itself. It checks for new versions in the background, downloads them, and installs when it's idle in the tray; or press **Restart to update** when it appears. Every update is checked against a signature before anything runs, so only official releases can install.

## Uninstall

Run **Uninstall Astrolabe.cmd** (in `%LOCALAPPDATA%\Programs\Astrolabe`, or in the folder you unzipped). It removes the app, its shortcuts and its start-with-Windows entry. Your recordings and settings are kept; delete the recordings folder and `%APPDATA%\Astrolabe` yourself if you want them gone. If the installer added FFmpeg, `winget uninstall -e --id Gyan.FFmpeg` removes it.

## Privacy

Your recordings, clips, stats and notes stay on your PC: Astrolabe never uploads them, and there's no account to sign in to. It only goes online for:

- **updates**: it checks this page for a new version and downloads it;
- **game pictures and names**: champion, item and augment pictures from Riot's and CommunityDragon's public game data, kept on your PC (nothing about you is sent);
- **Feedback**, only when you press **Send**. Logs are attached only if you tick the box, and you can see exactly what's in them first.

Sharing a game or clip makes an `.astr` file on your PC; you choose who to send it to.

**Astrolabe doesn't change the game's files or read its memory: it records the League window like OBS does, and reads the information the League client and game make available to apps on your PC.**

## Troubleshooting

- **The video is black**: set League to Borderless or Windowed.
- **An audio track is silent**: press **Test** next to it in Settings. On Windows 10, use **System sound** for the game, Discord and Spotify tracks.
- **"Windows protected your PC"**: click **More info > Run anyway**.
- **It says FFmpeg is missing**: run `Install Astrolabe.cmd`; it installs FFmpeg.
- **Something else**: open the **Feedback** tab, choose **Bug report**, describe what happened, and tick **Attach my logs**. It goes straight to the developer.

---

Astrolabe isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
