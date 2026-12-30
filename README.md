<p align="center"><img src="images/banner.jpg" alt="Groovelle: DJ Vee, a smiling record with sunglasses and headphones, inside a ring of dancing bars" width="100%"></p>

<h3 align="center">YouTube Music, with more groove.</h3>

<p align="center">A light, fast YouTube Music player for Windows, with your library, synced lyrics,<br>a real equalizer, and a look that follows the song.</p>

<p align="center">
  <a href="https://github.com/george-dem/groovelle/releases/latest"><b>⬇️ Download the newest version</b></a>
  &nbsp;·&nbsp; <a href="#-what-it-does">✨ What it does</a>
  &nbsp;·&nbsp; <a href="#-start">🚀 Start</a>
  &nbsp;·&nbsp; <a href="#%EF%B8%8F-shortcuts">⌨️ Shortcuts</a>
  &nbsp;·&nbsp; <a href="#-good-to-know">💡 Good to know</a>
</p>

<p align="center">
  <a href="trailer.mp4"><img src="images/trailer.webp" alt="From the trailer: DJ Vee dances to the beat, the now playing page swings in, and the styles change in time with the music" width="100%"></a>
  <br><a href="trailer.mp4"><b>▶️ Watch the trailer</b></a> <sub>35 seconds. Turn the sound on!</sub>
</p>

Groovelle isn't a website in a window. It is a program of its own, written in Rust, made for one thing: putting on music and enjoying it. Sign in and your playlists, likes and mixes are there. Or don't, and just listen.

![The home page of Groovelle](images/home.webp)

## ✨ What it does

### 🎧 See the music

The now playing page takes its colours from the cover, glows softly behind it, and moves with the song.

![Now playing: a large cover with a visualizer under it, and the queue beside it](images/now.webp)

- 📊 **Live visualizer** in white, your style's colour, or the colours of the song
- 🌈 **Album colours and ambient glow**, each with its own switch
- 📜 **The queue beside it**: see what is next, and jump to any song
- ♾️ **Autoplay and mixes**: similar songs keep coming, and you can steer them

### 🎤 Sing along

Lyrics that follow the song, line by line.

![Synced lyrics next to the cover](images/lyrics.webp)

### 🎚️ Shape the sound

Groovelle always asks for the best audio quality YouTube offers for a song. The rest is up to you.

![The ten-band equalizer with its presets](images/equalizer.webp)

- 🎛️ **Ten-band equalizer** with 25 presets, from Bass boost to Small speakers, or your own
- 🌊 **Crossfade**: the end of one song blends into the next
- 🔊 **Audio compressor**: evens out quiet and loud parts
- ⏩ **Playback speed** and **Skip Silences**
- ⏭️ **SponsorBlock**: skips the parts of music videos that aren't music, if you turn it on
- 🔌 **Another output device?** The music moves over while it plays

### 📚 Your whole library

Playlists, songs, albums, artists, downloads and history, with search, Explore and full artist pages.

![The library](images/library.webp)

- 📝 **Playlists**: make, edit, sort and share them, give them a cover, or invite others to add songs
- 📌 **Pin** what you love to *Listen again*
- 💾 **Downloads**: keep songs or whole playlists on your PC and play them offline
- 🕘 **History**: go back to a song, or remove it from your history
- 👥 **Profiles**: several Google accounts, plus an anonymous one that keeps no history

![An artist page](images/artist.webp)

### 🎨 Pick your vibe

<p align="center"><img src="images/icons.webp" alt="DJ Vee in 13 colours" width="100%"></p>

**13 styles**, each with its own DJ Vee. A style changes the whole player and its icon too: in the window, the taskbar, your shortcuts, and even the program file itself. Square or round, as you like.

![The home page in eight of the styles](images/styles.webp)

### ⬆️ New versions with one click

Groovelle tells you when there is a new version. Press **Download**, then **Install** and hold for three seconds, and it restarts as the new one. Everything you set up stays, and nothing is installed by itself.

## 🚀 Start

1. Download **Groovelle.zip** from the [newest release](https://github.com/george-dem/groovelle/releases/latest).
2. Unpack the whole folder to a place where it can stay, for example Documents.
3. Open **groovelle.exe**. There is nothing to install.

> [!NOTE]
> Windows may say *"Windows protected your PC"*, because the program isn't signed. Choose **More info**, then **Run anyway**.

You need 64-bit Windows 10 or 11 and an internet connection. Signing in uses Microsoft's WebView2, which Windows 11 already has; on Windows 10 you may need to get the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

| You want to | Do this |
|---|---|
| Use your own library | Click the picture at the top and add a Google profile |
| Change how it looks | **Settings**, then choose a style |
| Open the equalizer or the effects | The buttons in the bar at the bottom |
| Keep a song for offline | **⋮** on the song, then **Download** |
| Hear more like a song | **⋮** on the song, then **Start mix** |

## ⌨️ Shortcuts

| | |
|---|---|
| <kbd>Space</kbd> | Play or pause |
| <kbd>Ctrl</kbd> <kbd>→</kbd> · <kbd>Ctrl</kbd> <kbd>←</kbd> | Next or previous song |
| <kbd>Ctrl</kbd> <kbd>K</kbd> | Search |
| <kbd>Esc</kbd> | Close what is open |

The media keys on your keyboard and headphones work too.

## 💡 Good to know

- 🔒 **Signing in** happens on Google's own page. Groovelle never sees your password. The sign-in is stored encrypted on your PC, for your Windows account only.
- 🌐 **What goes online**: Groovelle talks to YouTube Music, and to GitHub to look for new versions. Synced lyrics ask [lrclib.net](https://lrclib.net) by song title and artist. SponsorBlock sends the video's ID to sponsor.ajay.app, and is off until you turn it on.
- 📁 **Your data** is in `%LOCALAPPDATA%\Groovelle`. To remove Groovelle, delete its folder and that one.
- ⏳ **The first song** after a YouTube update can take a little longer to start. After that it is quick again.
- 🧩 **Unofficial**: Groovelle isn't made, approved or supported by YouTube or Google. When YouTube changes something, a part of it may stop working until the next version.

## 🎁 Made with

[yt-dlp](https://github.com/yt-dlp/yt-dlp), [Python](https://www.python.org) and [QuickJS-ng](https://github.com/quickjs-ng/quickjs), which come in the zip with their licences, [egui](https://github.com/emilk/egui), lyrics from [LRCLIB](https://lrclib.net), and [SponsorBlock](https://sponsor.ajay.app).

<p align="center"><br><img src="images/icon.png" alt="DJ Vee" width="72"><br><sub>The covers in the pictures belong to their artists and labels. The trailer's music was made for Groovelle.</sub></p>
