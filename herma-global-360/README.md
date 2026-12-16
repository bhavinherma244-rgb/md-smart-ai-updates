# HERMA GLOBAL 360 — update host

Auto-update files for **HERMA GLOBAL 360** (GST desk + Advocate desk), HERMA GLOBAL LLP.

- `latest.json` — version manifest: version, file name, sha256, Ed25519 signature, notes.
- `update-<version>.zip` — the program files of that version (no customer data, no keys).

A customer copy reads `latest.json` from
`https://raw.githubusercontent.com/mdassociatesvapi-ship-it/md-smart-ai-updates/main/herma-global-360/latest.json`,
downloads the zip, checks the sha256 **and the seller's signature**, backs up the current program, installs and restarts.
An update that is not signed with the seller's private key (kept only on the owner's PC) is refused.

Both files are made on the owner's PC (Settings > Licence > "Update file") — do not edit them by hand.
