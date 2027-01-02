<p align="center">
  <img src="src-tauri/icons/icon.png" width="96" alt="Guppy for Windows">
</p>

<h1 align="center">Guppy for Windows</h1>

<p align="center">
  A clean, minimal YouTube downloader and local audio converter for Windows, built with Tauri v2 and React.
</p>

<p align="center">
  <a href="https://github.com/duck28/guppy-for-windows/releases/latest"><img src="https://img.shields.io/github/v/release/duck28/guppy-for-windows?style=flat-square" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"></a>
  <a href="https://guppy.rollando.dev"><img src="https://img.shields.io/badge/website-guppy.rollando.dev-111111?style=flat-square" alt="Website"></a>
  <a href="https://github.com/duck28/guppy-for-windows/wiki"><img src="https://img.shields.io/badge/docs-GitHub%20Wiki-2ea44f?style=flat-square" alt="Wiki Docs"></a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/duck28"><img src="https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
  <a href="https://buymeacoffee.com/rollando"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>
</p>

<p align="center"><img src="assets/demo.gif" alt="Guppy for Windows demo" width="840" /></p>

## What is Guppy for Windows?

Guppy is a fast, clutter-free Windows app for downloading YouTube videos and audio and converting local media files. Paste a link, choose **Video** or **Audio**, and download. Powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org), it automatically uses copies already on your PC (winget, Scoop, Chocolatey, pip, or PATH) or downloads them in one click via **Set Up**, with **Settings › Update** to keep `yt-dlp` up to date.

On macOS? Check out [Guppy for Mac](https://github.com/duck28/guppy-for-mac), which does the same things.

> Please only download content you have the right to download.

## Key Features

- **Video Downloads:** Save MP4, MKV, or WebM from 360p up to 4K. MP4 prefers H.264/AAC for broad playback compatibility.
- **Audio Extraction:** Download directly as MP3, M4A (AAC), Opus (128–320 kbps), or lossless FLAC and WAV.
- **Playlist Support:** Paste a playlist link to add every video to the queue.
- **Local File Converter:** Drag and drop audio or video files onto the window to convert them to your chosen audio format.
- **Cover Art & Metadata:** Automatically embeds title, artist, chapters, and thumbnail (optional in Settings).
- **Download Queue:** Runs two downloads concurrently with live progress, speed, and time remaining—cancel, retry, play, or reveal any file in Explorer.
- **Smart Clipboard:** Picks up a YouTube link on your clipboard when you switch to Guppy.

## Download & Install

Requires **Windows 10 or 11 (64-bit)** with the WebView2 runtime (already included in Windows 11; installed automatically on Windows 10 if needed).

Download an installer from the [latest release](https://github.com/duck28/guppy-for-windows/releases/latest):

- `Guppy_<version>_x64-setup.exe` — per-user installer, no administrator rights needed (recommended)
- `Guppy_<version>_x64_en-US.msi` — Windows Installer package for administrator or multi-PC installs

> **First run (unsigned installer):** Installers are not code-signed. Your browser may warn that the file isn't commonly downloaded (in Edge: **⋯ › Keep › Show more › Keep anyway**), and Microsoft Defender SmartScreen may show **Windows protected your PC**—click **More info**, then **Run anyway**.

**Verify a download:** Every release installer includes GitHub build provenance attestation. Verify with the [GitHub CLI](https://cli.github.com):

```powershell
gh attestation verify Guppy_<version>_x64-setup.exe --repo duck28/guppy-for-windows
```

## Documentation

Technical documentation, architecture notes, and contributor guides live in the [GitHub Wiki](https://github.com/duck28/guppy-for-windows/wiki):

- [Home](https://github.com/duck28/guppy-for-windows/wiki/Home) — Documentation overview and links
- [Architecture](https://github.com/duck28/guppy-for-windows/wiki/Architecture) — Tauri v2 + React layout, tool discovery, CSP, and privacy
- [Building from Source](https://github.com/duck28/guppy-for-windows/wiki/Building-from-Source) — Prerequisites, dev mode, production builds, and NSIS/MSI packaging
- [Development and Testing](https://github.com/duck28/guppy-for-windows/wiki/Development-and-Testing) — Cargo tests, CI workflow, and release process

## Support

Guppy is free and open source. If you find it useful, consider supporting its development:

- [Sponsor on GitHub](https://github.com/sponsors/duck28)
- [Buy Me a Coffee](https://buymeacoffee.com/rollando)

## License

[MIT](LICENSE)
