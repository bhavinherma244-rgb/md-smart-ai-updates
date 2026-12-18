# MD tools - auto-update files (M D Associates, Vapi)

(c) 2026 M D Associates, Vapi - Bhavin Herma. All rights reserved. Proprietary software - no source code is published here.

| Folder | Tool | Client reads |
|---|---|---|
| `01-refund` | MD Refund Pro | `md-tools/01-refund/version.json` |
| `02-tally-entry` | MD Tally Pro | `md-tools/02-tally-entry/version.json` |
| `03-gstr1-3b` | MD GST Returns Pro | `md-tools/03-gstr1-3b/version.json` |
| `05-audit` | MD Audit Pro | `md-tools/05-audit/version.json` |

Each `version.json` has the version, notes, the SHA-256 and the link of the zip. The tool downloads the zip only if the
SHA-256 matches, keeps `data\` (clients, settings, licence) and restarts. The zip has compiled byte-code (Python 3.10-3.14), not source.
