# Cool PC Pro — updates

Public channel for **Cool PC Pro** update packages.

The app checks `update.json` once a day:

    https://raw.githubusercontent.com/arsenzr-ui/coolpc-updates/main/update.json

and downloads `CoolPC.hta` from this repository. Before installing, the app verifies
the RSA-2048 signature of the manifest and the SHA-256 hash of the file, so a modified
file is rejected. User data (`%LOCALAPPDATA%\CoolPC_Data`) is never touched by updates.

| File | Purpose |
|---|---|
| `update.json` | version, file name, SHA-256 and signature |
| `CoolPC.hta`  | the application itself |
| `coolpc.ico`  | application icon |