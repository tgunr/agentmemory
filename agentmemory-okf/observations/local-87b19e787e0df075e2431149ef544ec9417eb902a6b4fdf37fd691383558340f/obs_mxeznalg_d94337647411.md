---
type: CommandRun
title: Project file discovery in CTC repository
description: Ran find command to list web and document files in /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC
resource: agentmemory://observation/obs_mxeznalg_d94337647411
tags: ["file discovery", "find command", "repository structure", "commandrun"]
timestamp: 2026-12-08T17:43:47.044638+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 3
confidence: 1
---
# Summary

A terminal find command was run in the CTC repository to discover web and document files (HTML, CSS, JS, JSX, TSX, MD, PY), excluding node_modules. The command completed successfully in 153 ms and returned 17 files spread across Government, Marketing, and Legal directories, including configuration scripts, preview HTML files, and markdown documentation.

## Facts
- Command executed: find . -type f \( -name "*.html" -o -name "*.css" -o -name "*.js" -o -name "*.jsx" -o -name "*.tsx" -o -name "*.md" -o -name "*.py" \) | grep -v node_modules | head -100
- Working directory: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC
- Command duration: 153 ms, exit code: 0, no errors
- 17 files matched across Government, Marketing (card-back, ctc-logo), and Legal directories
- Notable files: Government/Federal.md, VoIP-Phone-System.md, Legal/VA_Family_Business_Guide_v2.md, Marketing/ctc-logo/board.html, sheet.html, gen3.py, export.py

## Concepts
- file discovery
- find command
- repository structure

## Files
- `./Government/Federal.md`
- `./VoIP-Phone-System.md`
- `./Marketing/card-back/build_card_back.py`
- `./Marketing/card-back/README.md`
- `./Marketing/card-back/card-back-preview.html`
- `./Marketing/ctc-logo/board.py`
- `./Marketing/ctc-logo/index.html`
- `./Marketing/ctc-logo/variants.py`
- `./Marketing/ctc-logo/VoIP-Phone-System copy.md`
- `./Marketing/ctc-logo/dist/preview.html`
- `./Marketing/ctc-logo/dist/README.md`
- `./Marketing/ctc-logo/export.py`
- `./Marketing/ctc-logo/README.md`
- `./Marketing/ctc-logo/board.html`
- `./Marketing/ctc-logo/sheet.html`
- `./Marketing/ctc-logo/gen3.py`
- `./Legal/VA_Family_Business_Guide_v2.md`

_Importance: 3 · Confidence: 1_
