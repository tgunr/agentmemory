---
type: file_write
title: Create GitHub NFC app search script
description: Python script querying GitHub API for real Swift/NFC open-source repositories
resource: agentmemory://observation/obs_muq3glp8_372a4d860c59
tags: ["GitHub REST API repository search", "Python urllib.request", "NFC and Swift iOS apps", "SPDX license metadata", "file_write"]
timestamp: 2026-10-01T22:16:54.230560+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 4
confidence: 1
---
# Summary

Created a script to search GitHub for real open-source iOS/Swift NFC applications so results come from live API data rather than fabricated examples. The script batches several repository queries and summarizes the highest-star projects with license and description details.

## Facts
- Wrote /tmp/nfc_search.py (1381 bytes), a Python 3 script using urllib.request and json to query the GitHub repository search API.
- Script defines seven queries including nfc language:swift, ndef language:swift, corenfc language:swift, nfc tag writer ios, nfc inventory, topic:nfc language:swift, and nfc ios app stars:>10.
- Requests use sort=stars, order=desc, per_page=15, a 2-second delay between queries, and print star counts, SPDX license IDs, descriptions, then a top-25 by-stars summary.
- File was written and verified with lint status ok; it explicitly avoids fabricated data by querying live GitHub results.

## Concepts
- GitHub REST API repository search
- Python urllib.request
- NFC and Swift iOS apps
- SPDX license metadata

## Files
- `/tmp/nfc_search.py`

_Importance: 4 · Confidence: 1_
