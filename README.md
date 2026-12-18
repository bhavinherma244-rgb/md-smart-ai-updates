# MD SMART AI — update host

This repo hosts auto-update files for **MD SMART AI / MD Auto Tool** (M D Associates, Vapi).

- `latest.json` — version manifest the tool reads (version, sha256, zip_url).
- `MD_SMART_AI_Update_v12.36.zip` — the update package for the current version.

The tool checks `latest.json`, compares the version, downloads the zip from `zip_url`,
verifies the sha256, then installs and restarts. Do not edit by hand unless you know the format.

Other tools hosted here: `md-gst/` (MD GST Bulk Downloader), `herma-global-360/` (HERMA GLOBAL 360).

MD numbered tools (01 Refund, 02 Tally Entry, 03 GSTR-1/3B, 05 Audit): see `md-tools/README.md`.
