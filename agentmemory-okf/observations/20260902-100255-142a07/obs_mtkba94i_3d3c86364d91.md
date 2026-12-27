---
type: file_write
title: Updated apple-mail skill docs and added grep_mail.sh script
description: skill_manage applied 4 operations: 3 patches and 1 write_file
resource: agentmemory://observation/obs_mtkba94i_3d3c86364d91
tags: ["Apple Mail V10 store search", "grep literal matching", "scripts/grep_mail.sh", "file_write"]
timestamp: 2026-09-02T16:29:35.535543+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

Updated the apple-mail skill documentation with safer Mail V10 store search practices, including warnings about literal grep matching, single-term invocation requirements, spaced mailbox names, and Sent-mail false positives. Added steps for order/tracking regex searches and Apple Notes lookup, plus a support files section. Created scripts/grep_mail.sh as a single-term grep wrapper to replace failing multi-term loops.

## Facts
- 4 operations applied to skill "apple-mail": 3 patches + 1 write_file, all succeeded
- Created scripts/grep_mail.sh — single-term recursive grep of ~/Library/Mail/V10 that avoids exit-255 multi-term loops
- Documentation pitfalls added: grep is literal (search "print head", "print-head", "printhead" variants), one term per invocation, quote mailbox paths with spaces, verify Sent hits by date and recipient
- Added steps: loose regex for order/tracking numbers, search Apple Notes for serials/Kickstarter identifiers
- Support files section now lists scripts/read_emlx.py and scripts/grep_mail.sh

## Concepts
- Apple Mail V10 store search
- grep literal matching
- scripts/grep_mail.sh

## Files
- `scripts/grep_mail.sh`

_Importance: 5 · Confidence: 1_
