# Security

## Report a problem

Please **don't** open a public issue for a security problem. Use
[Report a vulnerability](../../security/advisories/new) on this repository's
Security tab; only the maintainer can see it. Include the version
(Help › About), your system, and steps to reproduce.

You'll get a reply within 7 days. Fixes ship to the website first and reach
the desktop app on its next start.

## What's covered

- The desktop app (`.deb`, `.AppImage`, snap) and the website it runs.
- File handling for `.craftimon`, `.craftimontheme` and `.craftimonmath`.

## How releases are protected

- Built only by GitHub Actions from the private source repository.
- Each release lists SHA-256 checksums (`SHA256SUMS`); check a download
  before installing (see README).
- The app runs with Electron's sandbox and context isolation; pages can save
  only to files you opened.
- The website sends a strict Content-Security-Policy; code scenes run in
  sandboxed frames.
