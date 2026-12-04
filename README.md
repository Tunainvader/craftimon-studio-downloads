# Craftimon Studio — downloads

Installers for **Craftimon Studio**, an app for technical content that moves:
scenes, equations, charts, 3D and animation. This repository holds release
files only; the source code is not here.

Use it in the browser: https://craftimonstudio-beta.pages.dev

## Linux

Get the files from [Releases](../../releases).

| Package | Install |
|---|---|
| Snap Store (Ubuntu and most distributions) | `sudo snap install craftimon-studio` |
| `.deb` (Ubuntu, Debian, Mint, Pop!_OS) | `sudo apt install ./craftimon-studio_*_amd64.deb` |
| `.rpm` (Fedora, RHEL, Rocky, Alma) | `sudo dnf install ./craftimon-studio-*.x86_64.rpm` |
| `.AppImage` (any distribution, no install) | `chmod +x Craftimon-Studio-*.AppImage` then run it |

The AppImage needs FUSE 2. On Ubuntu 22.04 and newer, install it with
`sudo apt install libfuse2t64` (22.04: `libfuse2`), or run the file with
`--appimage-extract-and-run`.

The `.deb` and `.rpm` register `.craftimon`, `.craftimontheme` and `.craftimonmath`
files, so they open in the app on double-click. The app keeps itself up to
date with the website; install a newer package for desktop updates (the snap updates itself).

## Check a download

Each release has a `SHA256SUMS` file. In the download folder:

```
sha256sum --check --ignore-missing SHA256SUMS
```

Every file should say `OK`. Every file is the output of a GitHub Actions build
of the private source repository, unchanged; `SHA256SUMS` holds the checksums
that build printed, and each release names its build run.

## Problems

Bugs: open an [issue](../../issues). Security: see [SECURITY.md](SECURITY.md).
