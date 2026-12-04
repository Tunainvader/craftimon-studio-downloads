# Craftimon Studio — downloads

Installers for **Craftimon Studio**, an app for technical content that moves:
scenes, equations, charts, 3D and animation. This repository holds release
files only; the source code is not here.

Use it in the browser: https://craftimonstudio-beta.pages.dev

## Linux

Get the files from [Releases](../../releases/latest).

| Package | Install |
|---|---|
| `.deb` (Ubuntu, Debian, Mint, Pop!_OS) | `sudo apt install ./craftimon-studio_*_amd64.deb` |
| `.AppImage` (any distribution) | `chmod +x Craftimon*.AppImage` then run it |
| Snap Store | `sudo snap install craftimon-studio` (when listed) |

The `.deb` registers `.craftimon`, `.craftimontheme` and `.craftimonmath`
files, so they open in the app on double-click. The app keeps itself up to
date with the website; install a new `.deb` for desktop updates.

## Check a download

Each release has a `SHA256SUMS` file. In the download folder:

```
sha256sum --check --ignore-missing SHA256SUMS
```

Every file should say `OK`. Releases are built by GitHub Actions from the
private source repository; nothing is uploaded by hand.

## Problems

Bugs: open an [issue](../../issues). Security: see [SECURITY.md](SECURITY.md).
