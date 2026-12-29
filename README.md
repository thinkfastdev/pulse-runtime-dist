# pulse-runtime-dist

Static Windows x64 runtime package mirror and SHA-256 release manifest archive.

## Release Layout

Each tagged release contains:

- `manifest.json` — machine-readable channel metadata (version, build timestamp, URL, size, SHA-256)
- `pkg-win64-stable.zip` — stable x64 runtime package
- `pkg-win64-dev.zip` — preview/dev x64 runtime package
- `SHA256SUMS.txt` — plaintext SHA-256 checksums
