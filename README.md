# Stream Manager AI — Update Feed

This public repository hosts the stable update manifest for Stream Manager AI.

## Stable manifest

The updater should check:

`https://raw.githubusercontent.com/michaelv-svg/Streammanager/main/latest.json`

The manifest is intentionally marked as **not published** until a real, tested release archive has been uploaded and its SHA-256 checksum has been verified.

## Publishing a release

For each release:
1. Build and test the complete update package.
2. Upload the archive to a GitHub Release in this repository.
3. Calculate the archive's SHA-256 checksum.
4. Update `latest.json` with the exact release asset URL, checksum, version, and release notes.
5. Set `published` to `true` only after the asset is publicly downloadable.

Never publish a guessed download URL or checksum.

## Update safety requirements

The Stream Manager AI updater should verify the checksum before installation, stage updates before applying them, preserve user data and local configuration (including `.env`, `.venv`, databases, replays and clips), create a backup, and provide rollback on failure.

All replay analysis and AI inference remain local. This repository is only for update metadata and release packages.
