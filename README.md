# Astrolabe

Astrolabe records your League of Legends games and turns each one into a reviewable VOD. Every kill, death, objective and tower is marked on the timeline, you can clip moments with one key, and your stats add up across games so you can see what's working.

**[Download the latest version](https://github.com/stella-etoile/astrolabe-release/releases/latest)**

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
- gets **FFmpeg** (the recording engine) if you don't have a recent enough one, using Windows' own package manager when it can;
- adds Start menu and desktop shortcuts;
- checks that recording will work on your PC, then opens Astrolabe.

You can delete the unzipped folder afterwards.

### First-time setup

In Astrolabe, open **Settings**:

1. **Recordings folder**: where videos go. Pick a drive with room to spare.
2. **Audio tracks**: choose your microphone and which apps to record, then press **Test** next to each one to check it picks up sound.
3. **Record these modes**: turn off any modes you don't want recorded (they still show up in the match history).

That's it. Open the League client and play: the status in the top bar shows **Watching for games**, then **Recording** during a game.

## Using it

- **After a game**, it appears at the top of **Matches**. Click it to watch.
- **In the game view**: Space plays and pauses, ← / → skip 5 seconds, J / L jump to the previous or next marker, and I / O set the start and end of a clip. Press **D** to pause and draw on the frame.
- **Clips and screenshots** you take are listed under **Files**, where you can trim them.
- **Closing the window** keeps Astrolabe running in the tray (by the clock), so it keeps recording. Right-click the tray icon to quit. Settings → App can start it with Windows.

## Updates

Astrolabe updates itself. It checks for new versions in the background, downloads them, and installs when it's idle in the tray; or press **Restart to update** when it appears. Every update is checked against a signature before anything runs, so only official releases can install.

If you installed a version from before 1.0.0, download and install 1.0.0 once by hand; it updates itself from then on.

## Uninstall

Run **Uninstall Astrolabe.cmd** (in `%LOCALAPPDATA%\Programs\Astrolabe`, or in the folder you unzipped). It removes the app, its shortcuts and its start-with-Windows entry. Your recordings and settings are kept; delete the recordings folder and `%APPDATA%\Astrolabe` yourself if you want them gone. If the installer added FFmpeg, `winget uninstall -e --id Gyan.FFmpeg` removes it.

## Privacy

Your recordings, stats and notes stay on your PC. Astrolabe doesn't upload anything on its own. The only things that leave your PC are:

- an `.astr` file, when you choose to share one;
- the **Feedback** tab, only when you press **Send**. Logs are attached only if you tick the box, and you can see exactly what's in them first;
- the update check, which downloads a small file from this page.

Astrolabe doesn't change the game's files or read its memory: it records the League window like OBS does, and reads the information the League client and game make available to apps on your PC.

## Troubleshooting

- **The video is black**: set League to Borderless or Windowed.
- **An audio track is silent**: press **Test** next to it in Settings. On Windows 10, use **System sound** for the game, Discord and Spotify tracks.
- **"Windows protected your PC"**: click **More info → Run anyway**.
- **It says FFmpeg is missing**: run `Install Astrolabe.cmd` again; it fetches FFmpeg.
- **Something else**: open the **Feedback** tab, choose **Bug report**, describe what happened, and tick **Attach my logs**. It goes straight to the developer.

---

Astrolabe isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
