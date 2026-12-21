<div align="center">

<img src="docs/icon.png" width="112" alt="ClipForge AI icon">

# ClipForge AI

**Turn hours of gaming streams into highlight clips, beat-synced montages and ready-to-upload YouTube packages, on your own Windows PC.**<br>
Free, local and private: your videos never leave your computer. A native **Rust** application.

<a href="https://github.com/infernoxc/ClipForge-App/releases/latest/download/ClipForge-Setup.exe"><img src="docs/download.svg" width="440" alt="Download ClipForge AI for Windows"></a>

<a href="https://github.com/infernoxc/ClipForge-App/releases/latest"><img src="https://img.shields.io/github/v/release/infernoxc/ClipForge-App?label=newest%20version&color=c20f18" alt="Newest version"></a>
<img src="https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white" alt="Built with Rust">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows&logoColor=white" alt="Windows 10 and 11">

Windows 10 and 11 (64-bit), about 160 MB. The button always downloads the newest version. [All versions](https://github.com/infernoxc/ClipForge-App/releases)

</div>

## How to install

1. Press **Download ClipForge AI** above, then double-click the file you downloaded.
2. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. The installer has no paid signing certificate.
3. Click through the installer. ClipForge opens by itself in its own window and adds a desktop shortcut.
4. Import a video and press **Find highlights**.

Nothing else needs installing: ClipForge is one program and brings its own copy of FFmpeg. To close it fully, open **Stop ClipForge** from the Start menu.

**Already installed?** Open **Updates** in the left menu and press **Update now**. Coming from 0.5.0, your "ClipForge AI" shortcuts then open the new version; 0.5.0's videos stay on your PC but are not brought over, so import them again.

## What it looks like

![Highlights: your own kills found in a 3-hour stream, ready to edit or export](docs/highlights.png)

## What it does

**Finds the moments worth posting.** Point ClipForge at a long stream: a file on your PC, or a YouTube, Twitch or Kick video you have rights to. It reads the PUBG kill feed and the game's own "YOU KILLED" messages, listens for gunfire and your reactions, and works out your in-game name by itself. Each highlight covers the whole fight, from the first shots to the last, and it tells your kills from your teammates' and other players'.

**Keeps every gunshot on its picture.** Sound and picture share one frame-exact timeline in normal speed, slow motion and speed-ups. Slow motion sounds slowed down (or keeps its real pitch, your choice), the kill's effects land on the real gunshot, and you can move the sound earlier or later, change its pitch or fix a recording that drifts.

**Lets you fix anything the AI got wrong.** Every highlight has an Edit window: drag the start and end, play the selection, save, or go back to the AI's choice.

![Montage: the preview on the left, every choice on the right, re-rendered when you change something](docs/montage.png)

**Cuts montages to the beat.** Pick your clips and a song, and every cut and kill lands on the beat. The preview re-renders as you change the style, order, edit feel, song or volumes. Free full-length songs come from many genres and countries, and ClipForge picks the strongest bass part for your length. Your voice and gun sounds keep their true speed and pitch through every slow-motion and speed ramp.

![Upload package: a thumbnail from a kill moment, plus title, description, tags and hashtags](docs/package.png)

**Makes the upload package for you.** Every export comes with a folder holding the video, a thumbnail taken at one of your kills, and a YouTube_Metadata.txt with a title, description, tags and hashtags. You can edit and copy every field. The text only claims what is really in the video.

**And more**

* **Auto-pilot:** tick it on the Import screen, add a video or paste a link, and ClipForge renders its best moments as vertical clips (1 to 10).
* **Send to Postiz:** save a finished video as a draft, schedule it or post it through your own Postiz.
* 42 editable styles, 30 caption designs and 21 fonts, with your own saved styles.
* A facecam box found automatically, with natural skin colour (colour grading touches the game picture only).
* Vertical, horizontal and square exports, 1080p to 4K, in 20 file types, including MP4, MOV, MKV, WebM, GIF, MP3 and WAV.
* Graphics-card encoding on AMD, NVIDIA and Intel when it works on your PC, with processor encoding otherwise.
* Dark and light mode, collapsible sections, and layouts that fit any window or monitor.
* A Troubleshooting page that checks everything ClipForge needs and repairs what it safely can.
* Updates from inside the app: open **Updates** in the left menu and press **Update now**.

![Light mode](docs/light.png)

## What you need

* Windows 10 (version 1903 or newer) or Windows 11, 64-bit.
* About 600 MB for the app, plus room for your videos.
* Internet the first time you use speech features and captions, because the speech models download then (up to 2 GB). The speech model is chosen to fit your PC's memory. Analysis, editing and exporting then work offline.
* A graphics card is optional.

![Troubleshooting](docs/troubleshooting.png)

## Built in Rust

Since 0.6.0 ClipForge AI is a native Rust program. The old version shipped a full Python runtime and a web-based interface; now it is one program plus its own copy of FFmpeg:

| | 0.5.0 (Python) | 0.7.0 (Rust) |
|---|---|---|
| Installer | 326 MB | 161 MB |
| Space used on the PC | about 1.2 GB | about 520 MB |

## Good to know

* **Games:** PUBG is fully supported. Valorant, Counter-Strike 2, Apex Legends, Fortnite and Call of Duty are experimental: highlights are found from sound and picture only, without kill-feed reading.
* **Music:** free songs are Creative Commons (CC BY, BY-SA or CC0) from Openverse, ccMixter and the Internet Archive, and ClipForge credits them for you. ClipForge never downloads chart hits. They play in YouTube's own player so you can preview your edit, and you add the song when you post.
* **Testing:** ClipForge has been tested on Windows 11 with an AMD graphics card, and with graphics-card encoding turned off. Other PCs are untested, so please [report any problem](https://github.com/infernoxc/ClipForge-App/issues).
* **YouTube, Twitch and Kick links** need the free yt-dlp program. The first time, open **Troubleshooting** and press **Repair** next to "YouTube and Kick downloads" to fetch it once.
* **Your files:** videos and clips are stored in `%LOCALAPPDATA%\ClipForge-RS` (0.5.0 used `%LOCALAPPDATA%\ClipForge`). Uninstalling removes the app and keeps them.
* **Rights:** only use videos and music you have the right to use.
* **Licences:** ClipForge includes FFmpeg and other open-source software under their own licences. The list and links are in `THIRD-PARTY-NOTICES.txt` in the install folder, and FFmpeg's source code is at [ffmpeg.org](https://ffmpeg.org/download.html).
