# Retroid Connect

A lightweight KDE launcher for connecting a Retroid Pocket 4 Pro to Linux via ADB and scrcpy, optimized for gaming and Discord screen sharing.

## Features
- ✓ **ADB device detection**
- ✓ **Authorization status detection**
- ✓ **KDE graphical interface**
- ✓ **scrcpy optimized for 60 FPS**
- ✓ **Audio streaming**
- ✓ **Discord-friendly window title**
- ✓ **Connection status notifications**
- ✓ **KDE application launcher integration**
- ✓ **Wayland compatible**

## Prerequisites

You need the following installed on your system:
- `adb` (Android Debug Bridge)
- `scrcpy`
- `kdialog` (Included in KDE Plasma)

On Garuda/Arch Linux:
```bash
sudo pacman -S android-tools scrcpy kdialog
```

## Installation

Copy the script to your `~/.local/bin/` folder and the `.desktop` file to `~/.local/share/applications/`:

```bash
mkdir -p ~/.local/bin
mkdir -p ~/.local/share/applications

cp retroid-connect ~/.local/bin/
chmod +x ~/.local/bin/retroid-connect

cp retroid-connect.desktop ~/.local/share/applications/
```

## Usage

1. Connect your Retroid Pocket 4 Pro to your PC via USB cable.
2. Open your KDE application menu and search for **Retroid Pocket 4 Pro** (or run `retroid-connect` from your terminal).
3. Make sure the console screen is on.
4. If it's the first time, the script will notify you to accept the RSA authorization on the console screen (Allow USB debugging).
5. Enjoy your console and its audio directly on your PC!

## Default scrcpy Options
- `--max-size=1920`
- `--max-fps=60`
- `--video-bit-rate=16M`
- `--audio-codec=opus`
- `--audio-bit-rate=128K`
- `--window-title="Retroid Pocket 4 Pro"`
