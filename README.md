# DEVO Retail – update channel

This repository only holds **signed release files** for the DEVO Retail desktop app.
There is no source code here.

Each release contains:

- `devo-retail.exe` – the app program
- `latest.json` – version, notes, SHA-256 checksum and an Ed25519 signature

The app checks `releases/latest/download/latest.json`, verifies the signature with the
public key built into the app, verifies the checksum of the download, backs up every
store, and rolls back automatically if the new version fails its self-check.
A file that was not signed with the DEVO release key is refused.
