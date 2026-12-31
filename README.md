<p align="center"><img src="docs/ruri.webp" width="170" alt="Ruri, the RustReplay mascot"></p>

# RustReplay

A clipping app for Windows and Linux. It sits in the tray, keeps the last moments of your game in a buffer, and saves them when you press a key. A desktop app lets you browse, edit and share the clips, and change every setting.

![The settings screen, with Ruri in the corner](docs/app.png)

## What it does

- **Instant replay and manual recording.** Save the last 30 seconds with `Alt+F10`, or 15 seconds, 1 minute or 5 minutes with other keys. `Alt+F9` starts and stops a recording. All of them can be rebound, including to mouse buttons.
- **In-game overlay.** `Alt+Z` opens controls, recent clips and quick settings in a band along the top of your game, with small corner icons for recording, the replay buffer and a muted mic. It is an ordinary window, so nothing is injected into games. A game in exclusive fullscreen covers it; use borderless.
- **Separate audio tracks.** A combined track first, then Game, Discord, Microphone, any apps you pick, and everything else.
- **Pick what is recorded.** One monitor, the active monitor, every monitor in separate files or side by side, a single window, or part of a screen. No game injection.
- **Webcam** as an overlay you can drag, place to the pixel, round, frame and cut out from a green screen, or as its own file.
- **"Ruri, clip that."** Say it and the clip is saved, hands on the game. Off until you switch it on, and it listens on your computer only. It works in 15 languages; English downloads 16 MB the first time. If she misses you, teach her your voice. She also takes "clip the last two minutes", "start recording", "stop recording", "mark that", "show me" and "call it ..." in English.
- **Squad clip.** Up to six friends. Anybody can request a clip of what just happened, and the others are asked to include their perspective. Clips go straight from PC to PC, and only after a yes. The host receives everybody's view, watches them side by side and can send the squad one finished video. Joining is free, hosting needs Pro.
- **Instant replay in the overlay.** See the last seconds again without leaving the game.
- **Clip look (Pro).** Your music card, your name, your logo or your webcam on every clip, set up once.
- **Reactions.** Finds laughs, screams and sudden silence in a recording. Pro cuts the best ones for you.
- **Recap** (Pro). One short video of the evening's best moments, cut to your own music.
- **Find a moment** (Pro, experimental). "Ruri, clip when he fell off" looks for it in what people said. Off by default, and it often misses.
- **Mark a moment.** A key drops a marker while you play. The editor jumps between them.
- **Editor.** Trim, cut out middle sections, crop (freeform, 9:16, 1:1, 16:9), and set the volume of each track.
- **Upright videos.** Your gameplay in the middle, your webcam on top and captions between them, for TikTok, Reels and Shorts.
- **Blur an area**, such as a name or a chat, or have the blur follow something that moves (Pro).
- **Your kills, clipped by themselves.** In Counter-Strike 2 and Dota 2, pick how many kills make a clip and how many seconds before the first one it starts. Deaths, assists and wins work too. The games report these themselves; RustReplay never reads their memory. Off until you switch it on.
- **Teach her a moment.** Draw a box around a win banner once, and it is clipped whenever it shows up, in any game.
- **Video editor.** Put clips, other videos, pictures and songs into one video, with transitions, effects, filters, text, animations and layers. Keyframes, speed curves, green screen, cutting to the beat, 4K and most of the looks are part of Pro.
- **Make it postable.** Finds the best stretch of a clip, as long as you choose, upright or wide.
- **Send to your phone** over your own Wi-Fi, with a code to scan.
- **Controller buttons** as hotkeys, and **setups you can share** with a friend.
- **Discord status.** Shows the game you clip and for how long. Every line, icon and button can be changed, single games can be hidden, and one switch turns it off.
- **Captions.** Press one button and the app writes down what people say, with a colour for each person or each audio track. Fix, move or retype them on the timeline. It runs on your computer, understands 26 European languages, and downloads its speech files the first time you use it (about 500 MB). Silence or bleep a single word; with separate tracks only that voice goes quiet.
- **Name titles on captions.** Give each person their own small title, above their words or in front of them.
- **Your music on your clips.** Shows what was playing: title, artist, album and cover, with a visualiser that moves to the sound and lyrics in time with the song. Works with players that tell Windows or Linux what they play, and you can add a song by hand. Drag it where you like and change how it looks.
- **Translated captions** (Pro). A second language under the first, or in its place: from any of 64 languages into any other. Common pairs with English download about 110 to 150 MB each; one 640 MB download covers all the rest.
- **Find a clip by what was said in it**, once it has captions.
- **Several clips at once** (Pro). Caption or export a whole selection.
- **Sharing.** Copy the file, export for Discord (under its size limit), TikTok or YouTube, upload to RustReplay for a link on your own subdomain (Pro), or to e-z.host with your own API key (Pro).
- **Storage limit** that warns you, deletes the oldest clips, or stops saving. Favourites are never deleted automatically.
- **Ruri**, who types, dances, films and drinks bubble tea in the corner of the app and in the overlay. She can be switched off, silenced or replaced with your own picture.
- **Settings for all of it.** Exact sizes and positions, colours, fonts, sounds, panel order, file names, encoder tuning and editor keys. Search finds any of them, and you can save the lot to a file.

![The in-game overlay, with Ruri typing at its left end](docs/overlay.png)

## Download

There is one download. It starts as Free, and adding a key under **Settings > Licence** switches on Pro. Installed copies tell you about new versions and update themselves when you agree.

| System | Download | Needs |
| --- | --- | --- |
| Windows | [Installer](https://github.com/HexagonalStandoff/RustReplay/releases/latest/download/RustReplay-Windows.exe) | Windows 10 version 2004 or later, 64-bit. The installer is not code signed, so SmartScreen may warn you the first time. |
| Linux | [AppImage](https://github.com/HexagonalStandoff/RustReplay/releases/latest/download/RustReplay-Linux.AppImage), [.deb](https://github.com/HexagonalStandoff/RustReplay/releases/latest/download/RustReplay-Linux.deb) or [.rpm](https://github.com/HexagonalStandoff/RustReplay/releases/latest/download/RustReplay-Linux.rpm) | 64-bit Intel or AMD, with PulseAudio or PipeWire. X11 or Wayland. |

Each release has a `SHA256SUMS.txt` to check your download against.

On Wayland, your desktop asks which screen to share the first time, and it may also ask you to confirm the shortcuts. That needs PipeWire and a desktop portal with screen sharing. If your desktop's portal has no global shortcuts, use an X11 session. Video previews in the editor use GStreamer: the `.AppImage` has what it needs, and the `.deb` and `.rpm` recommend the right packages.

By default the buffer only runs while a game is open. Change that in **Settings > Recording**.

## Free and Pro

| | Free | Pro |
| --- | --- | --- |
| Price | $0 | $4.99, once |
| Replay, recording, separate audio, editor | Yes | Yes |
| Overlay | Capture controls and status icons | Also recent clips and quick settings |
| Watermark on your videos | Logo, your @handle and our address | None |
| Recording quality | Up to 1080p at 60 fps | Above 1080p60, as far as your PC keeps up |
| Captions | Generate, edit, colour, silence words, in our own font | Also translate, light up each word, and use any font |
| Upright videos | Yes | Also save your layouts |
| Blur | A fixed area | Also follows what moves |
| Music on clips | Card, bar visualiser, one line of lyrics | Also blurred cover and light backgrounds, turning record, five more visualisers, karaoke, scrolling and word-by-word lyrics, own font and colours |
| Video editor | Unlimited videos, text, layers, speed, 29 looks, 1080p | Also all 72 looks, keyframes, speed curves, green screen, cutting to the beat, 4K |
| Several clips at once | No | Yes |
| "Ruri, clip that", more voice commands, markers, search by speech | Yes | Yes |
| Instant replay in the overlay | Yes | Yes |
| Squad clip | Join, share your view, get the finished video | Also host, receive every view, make one video of them |
| Reactions in a recording | Marked | Also cut into clips for you |
| Your own text, logo, webcam and music on every clip | Music only | Yes |
| Recap of the evening | No | Yes |
| Find a moment by what was said (experimental) | No | Yes |
| RustReplay uploads: links for pictures, clips, sound and text, up to 10 MB a file and 200 MB in all | No | Yes |
| Upload to e-z.host | No | Yes |
| Computers | Any number | 3 per key, swap them when you like |

[Get Pro](https://rustreplay.xyz/buy/) · [Find a key you bought](https://rustreplay.xyz/buy/key/) · [Manage your computers](https://rustreplay.xyz/devices/)

## Known limits

- Linux has been tested on X11 and on a GNOME-based Wayland session with an NVIDIA card. VA-API (AMD and Intel) and webcams are untested there.
- Linux cannot hide RustReplay's own popups and overlay from recordings.
- On Windows, tested on Windows 10 with an NVIDIA card only. AMD, Intel and CPU encoding are built in, and CPU encoding has been tested, but **AMD and Intel are untested**. Reports are welcome.
- Discord is captured as one source. Voices in a call cannot be split into separate tracks. Captions tell people apart by voice, which can go wrong with quiet voices, and singing in a game's music can be written down as speech.
- Captions have been tested on Windows and Linux.
- Music: on macOS, songs have to be added by hand. Songs playing in a web browser are left out unless you turn them on. Lyrics come from a free public collection, so some songs are missing, and the timing of single words within a line is an estimate. A few players report their position late after you skip.
- Showing a song's cover or lyrics does not give you the right to use the song. Video sites may mute or block clips with music in them.
- Capturing a single window on Windows 10 draws a yellow border around it. Windows does this. Recording a monitor does not.
- The CPU encoder always follows the bitrate, so "Fixed quality" and "Encoder effort" do nothing there.
- Exclusive fullscreen games may record as black. Use borderless windowed.
- If a game runs as administrator, RustReplay has to as well, or its hotkeys will not reach it.
- e-z.host uploads follow the request format used by other e-z.host clients. They have **not been tested against the live service** yet. Its limits are set to 20 MB, or 100 MB with "I am a pro user" ticked.

## Your data

Your clips stay on your computer unless you upload one or share it in a squad. There is no telemetry. While the Discord status is on, the Discord app on your computer is given the name of your game and when you started it, and Discord shows that to others. Game names and icons come from Discord's public list, which is downloaded whole about once a month. If you use a Pro key, the website stores the key's reference number, an ID made from each computer, its name, two dates and the country it was last seen in, so that you can manage your computers. The ID of a computer you add is also kept for about 30 days, even if you remove it, to stop keys being passed around. RustReplay asks GitHub whether there is a new version, which you can turn off under Settings, App. It also downloads the speech files from GitHub the first time you generate captions; your sound is never sent anywhere. When you open a clip with music in it, each song's title, artist, album and length are sent to [lrclib.net](https://lrclib.net), and nothing else. You can turn this off under Settings, Music, and look songs up one at a time instead. The songs heard are kept beside your clips, and you can turn that off under Settings, Music. Settings and logs live in `%APPDATA%\RustReplay` on Windows and `~/.config/RustReplay` on Linux. If you upload to RustReplay (Pro), the file, its name and size, the date, your upload settings and your key's reference number are kept, and anybody with the link can open the file. Delete files from the Uploads page at any time. Pictures uploaded as you copy them (off until you switch it on) are deleted after 1, 7 or 30 days. The e-z.host key is kept in Windows Credential Manager or the Linux keyring.

## Help

Ask on [Discord](https://rustreplay.xyz/discord), or [open an issue](https://github.com/HexagonalStandoff/RustReplay/issues). Leave your key and order number out of it.

## About this page

This page holds the finished downloads. The source code is not published. RustReplay is proprietary software under its [licence](LICENSE). The app includes FFmpeg under the LGPL, run as a separate program, and other libraries listed in [THIRD_PARTY.md](THIRD_PARTY.md).
