<p align="center">
  <img src="https://uooutlands.com/apple-touch-icon.png" alt="Ultima Online: Outlands logo" width="128" height="128">
</p>

<h1 align="center">Ultima Online: Outlands AppImage</h1>
<p align="center">A Linux AppImage for <a href="https://uooutlands.com">Ultima Online: Outlands</a>, a free Ultima Online shard.<br>
Goes great with <a href="https://github.com/Hezkore/appimage-installer">AppImage Installer</a>!</p>

<p align="center">
  <a href="https://github.com/GloriousEggroll/proton-ge-custom">
    <img src="https://img.shields.io/badge/Runs%20with-GE--Proton-4a86cf" alt="GE-Proton">
  </a>
  <a href="https://appimage.org">
    <img src="https://img.shields.io/badge/Platform-Linux%20x86__64-ffbc00" alt="Linux x86_64">
  </a>
  <a href="https://www.buymeacoffee.com/hezkore">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Donate-ffdd00?logo=buymeacoffee&logoColor=white" alt="Donate">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Hezkore/uo-outlands-appimage/releases/latest"><b>Download Here!</b></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Hezkore/appimage-installer/main/media/demo_install.png" alt="Ultima Online: Outlands in AppImage Installer, ready to install">
</p>

## Why

Outlands is a Windows game.\
To play it on Linux you normally install the right version of Wine or Proton yourself, start the launcher with it and find the settings that the game needs.

This AppImage does all of that for you.\
Download one file, open it and play.

## How

### The first start

The first time you open it, it downloads GE-Proton, which runs Windows games on Linux, and the official Outlands launcher.\
After that, the AppImage opens the launcher directly.

### Your files

The game, the launcher and GE-Proton are all in one folder, `~/.local/share/uooutlands/`.\
The folder needs a few GB.\
To use another folder, set `UOOUTLANDS_DATA_DIR` when you start the game:

```sh
UOOUTLANDS_DATA_DIR=~/Games/Outlands ./Ultima-Online-Outlands-*.AppImage
```

### Starting over

If the game no longer starts, use `--reinstall`.\
It deletes the installed game, with your settings, and downloads everything again:

```sh
./Ultima-Online-Outlands-*.AppImage --reinstall
```

## Install

Open the AppImage with [AppImage Installer](https://github.com/Hezkore/appimage-installer).\
It adds the game to your application menu and keeps the AppImage updated.

Or make it executable and run it:

```sh
chmod +x Ultima-Online-Outlands-*.AppImage
./Ultima-Online-Outlands-*.AppImage
```

## Building

You need `tar`, and `curl` or `wget`.\
Install `zenity` too, since the build puts it in the AppImage to show the setup windows.

Steps:
 1. Clone using `git clone https://github.com/Hezkore/uo-outlands-appimage`
 2. Run `./build.sh`

## Disclaimer

This project has no relationship with, and is not endorsed by, Ultima Online or Ultima Online: Outlands.
