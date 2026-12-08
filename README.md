# ＩＡＭ９５．ｅｘｅ

![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Svelte 5](https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![SvelteKit](https://img.shields.io/badge/SvelteKit-static-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/backend-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Tested on Windows](https://img.shields.io/badge/tested%20on-Windows-0078D6?style=flat-square)
![Status](https://img.shields.io/badge/status-work%20in%20progress-ff2a85?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-97ca00?style=flat-square)

<!--
Badges that need a GitHub repository. Replace USER/REPO and uncomment once the code is online:

![Last commit](https://img.shields.io/github/last-commit/USER/REPO?style=flat-square)
![Release](https://img.shields.io/github/v/release/USER/REPO?style=flat-square)
-->

**IAM-95** is a small desktop audio player with a Windows 95 / vaporwave look: bevelled
grey chrome, a glowing CRT display with scanlines, and six colour themes. It is built with
**Tauri v2**, **SvelteKit (Svelte 5)** and **TypeScript**.

> Built as a learning project. The code is kept small and readable on purpose.

---

## Screenshots

| | |
|---|---|
| [![Screenshot 1](static/Screenshot%202026-11-22%20235020.png)](static/Screenshot%202026-11-22%20235020.png) | [![Screenshot 2](static/Screenshot%202026-11-22%20235038.png)](static/Screenshot%202026-11-22%20235038.png) |
| [![Screenshot 3](static/Screenshot%202026-11-22%20235046.png)](static/Screenshot%202026-11-22%20235046.png) | [![Screenshot 4](static/Screenshot%202026-11-22%20235057.png)](static/Screenshot%202026-11-22%20235057.png) |
| [![Screenshot 5](static/Screenshot%202026-11-22%20235108.png)](static/Screenshot%202026-11-22%20235108.png) | [![Screenshot 6](static/Screenshot%202026-11-22%20235117.png)](static/Screenshot%202026-11-22%20235117.png) |

## Features

- **Add a folder**: scans the folder *and all its subfolders* for audio files
- **Reads tags**: title, artist, album, duration, bitrate and sample rate (via `music-metadata`)
- **CRT display**: status label (`NOW PLAYING` / `SCANNING 12／50` / `PAUSED`), flicker while
  scanning, repeat mode, scrolling title for long names, album, and `kbps ・ kHz` line
- **Transport**: play / pause, previous, next, repeat (off / once / all)
- **Seek bar** with drag support, and a **volume** slider
- **Playlist** with the playing row highlighted and scrolled into view (double-click to play)
- **Status bar**: track count, total time, and a theme switcher
- **Six themes**: Vaporwave95, Vaporwave95 v2, Vaporwave v3, Win95 Blue, Win98, Citypop
- **Remembers** your playlist, current song, volume, repeat mode and theme between launches
- Frameless, transparent window with a custom title bar

## Tech stack

| Part | Technology |
|---|---|
| App shell | Tauri v2 (Rust) |
| UI | SvelteKit + Svelte 5 (runes) |
| Language | TypeScript |
| Tags | [`music-metadata`](https://www.npmjs.com/package/music-metadata) |
| Plugins | `@tauri-apps/plugin-dialog`, `@tauri-apps/plugin-fs` |
| Storage | `localStorage` |
| Styling | one hand-written stylesheet (`src/app.css`) |

## Getting started

### 1. Prerequisites

- **Node.js** (LTS)
- **Rust** (install with [rustup](https://rustup.rs))
- Your system's Tauri dependencies, see
  <https://v2.tauri.app/start/prerequisites/>
  (on Windows: Microsoft C++ Build Tools and WebView2)

Check that everything is installed:

```
node -v
rustc --version
cargo --version
```

### 2. Install and run

```
npm install
npm run tauri dev
```

The first run compiles the Rust side and takes several minutes. Later runs are fast.
Config changes (`src-tauri/tauri.conf.json`, capabilities) are **not** hot-reloaded, so stop
the app with Ctrl+C and start it again after editing them.

### 3. Build an installer

```
npm run tauri build
```

The installer is written to `src-tauri/target/release/bundle/`.

## Using it

1. Click **⏏** and choose a folder. The CRT counts through the files while it scans.
2. The first song starts playing. Double-click any row in the playlist to play it.
3. Use the buttons, the seek bar and the volume slider.
4. Click the theme button in the status bar to cycle through the themes.

Scanned extensions: `mp3`, `flac`, `wav`, `ogg`, `m4a`, `opus`. Whether a file actually plays
depends on the codecs of your system's webview.

## Project structure

```
src/
  app.css                     the whole look: tokens, themes, components
  lib/
    player.svelte.ts          all player logic and state (one shared instance)
    scan.ts                   folder scan and tag reading
    storage.ts                tiny save/load helpers around localStorage
    theme.svelte.ts           theme list, switching and saving
    fmt.ts                    formatters: time, bitrate, sample rate, total time
    types.ts                  the Track type
    components/
      AppWindow.svelte        the outer window frame
      TitleBar.svelte         title bar and its buttons
      Crt.svelte              the CRT display
      Transport.svelte        seek bar, buttons, volume
      Playlist.svelte         the track list
      StatusBar.svelte        counts, total time, theme button
  routes/
    +layout.svelte            loads app.css
    +page.svelte              puts the components together
src-tauri/
  tauri.conf.json             window settings (frameless, transparent)
  capabilities/default.json   permissions for the window, dialog and fs
```

### How it fits together

- **`player.svelte.ts`** owns every piece of state (`tracks`, `index`, `time`, `volume`, ...) and
  wraps an invisible `Audio` element. Components only *read* from it and *call* its methods
  (`play`, `toggle`, `next`, `seek`, ...).
- **`scan.ts`** lists audio files recursively, reads each file's tags, and reports progress
  through a callback, which drives the `SCANNING 12／50` label.
- Local files are played through Tauri's asset protocol (`convertFileSrc`), which is enabled
  in `tauri.conf.json`.

## Saved data

Stored in `localStorage` under these keys:

| Key | Holds |
|---|---|
| `iam95:volume` | volume, 0 to 1 |
| `iam95:repeat` | `off`, `one` or `all` |
| `iam95:tracks` | the scanned playlist |
| `iam95:index` | the selected song |
| `theme` | the selected theme |

Saved values are checked when loaded, so old or damaged data cannot crash the player.
The restored song is selected but **not** started automatically.

## Known limitations

- **Scanning is slow for big libraries.** Each file is read whole just to get its tags. This is intentional, for a Windows 95 experience.
- The playback position is not saved, only the song.
- The development app and the installed app keep **separate** saved data.
- A song whose file was moved or deleted shows an error when played.

## Recommended editor setup

[VS Code](https://code.visualstudio.com/) with the
[Svelte](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode),
[Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) and
[rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
extensions.

## License

Released under the [MIT License](LICENSE).

The `music-metadata` library and the Tauri and Svelte packages are separate projects and keep
their own licenses.
