# scrub

A free video player for Windows and Mac that lights up the room: smooth playback at your screen's full refresh rate, a backlight glow around the picture, video walls, exact-frame seek-bar previews, AI subtitles made on your own computer, and pixel pets.

**Download:** grab the latest from [Releases](https://github.com/Gabriel-is/scrub-releases/releases/latest): the `windows-x64-setup.exe` for Windows, or a Mac `.dmg` (from 0.46 on: `macos-arm64` for Apple Silicon, and from 0.47 on `macos-universal`, which also runs on Intel Macs). Or visit [tobe.you](https://tobe.you).

## Installing on Windows

scrub isn't code-signed yet, so Windows may show a blue "Windows protected your PC" box. Click **More info**, then **Run anyway**. It's a one-time step.

## Installing on Mac

For Macs with Apple silicon (M1 or newer) running macOS 15 or later.

1. Open the `.dmg` and drag **scrub** onto **Applications**.
2. scrub isn't signed with an Apple developer certificate yet, so the first time, **right-click** (or Control-click) scrub in Applications, choose **Open**, then **Open** again.
3. If there's no Open button, click **Done**, go to **System Settings > Privacy & Security**, scroll down to the note about scrub, click **Open Anyway**, and confirm.

You only need to do this once. To play YouTube and other web links, also install yt-dlp (`brew install yt-dlp`).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Gabriel-is/scrub-releases/issues).

This repository holds releases only. scrub's source code is not public.

Each release also lists **Source code (zip)** and **(tar.gz)**. GitHub adds those links to every release automatically and they can't be removed. They contain only this repository (this README and the issue forms), not scrub's source.
