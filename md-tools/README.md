# MD tools - auto-update files (M D Associates, Vapi)

(c) 2026 M D Associates, Vapi - Bhavin Herma. All rights reserved. Proprietary software - no source code is published here.

| Folder | Tool | Client reads |
|---|---|---|
| `00-home` | MD Home (one icon for all tools, licence lock per tool) | `md-tools/00-home/version.json` |
| `01-refund` | MD Refund Pro | `md-tools/01-refund/version.json` |
| `02-tally-entry` | MD Tally Pro | `md-tools/02-tally-entry/version.json` |
| `03-gstr1-3b` | MD GST Returns Pro | `md-tools/03-gstr1-3b/version.json` |
| `04-gstr9` | MD GSTR-9 & 9C (04) | `md-tools/04-gstr9/version.json` |
| `05-audit` | MD Audit Pro | `md-tools/05-audit/version.json` |

Each `version.json` has the version, notes, the SHA-256 and the link of the zip. The tool downloads the zip only if the
SHA-256 matches, keeps `data\` (clients, settings, licence) and restarts. Every program file in the zip is encrypted byte-code (Python 3.10-3.14), not source.


## New client
Give only the `*_Setup_v*.exe` of the tool (link is `setup_url` in its version.json). It installs Python if missing, the parts, a Desktop icon,
and opens the tool. After that every update comes from this folder by itself.

One setup for everything: `00-home/MD_Home_All_Tools_Setup_v*.exe` installs MD Home + all 5 tools. Only the tools whose licence key is on the PC open.
