---
type: CommandRun
title: GitHub NFC Swift library search results
description: Ran nfc_search.py to query NFC-related Swift repositories on GitHub
resource: agentmemory://observation/obs_muq3h1xp_92b5391af51c
tags: ["NFC", "CoreNFC", "NDEF", "Swift", "iOS", "GitHub repository search", "commandrun"]
timestamp: 2026-10-01T22:17:15.273908+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

A terminal command ran a Python script to search GitHub for NFC-related Swift libraries. The output lists repository stars, licenses, and descriptions across three queries: general NFC, NDEF, and CoreNFC. This matters because it identifies candidate iOS NFC libraries for potential integration, with AndyQ/NFCPassportReader and treastrain/TRETJapanNFCReader being the most starred options.

## Facts
- Command executed: cd /tmp && python3 nfc_search.py 2&>1 | head -140
- Query "nfc language:swift stars:>5" returned 61 total results
- Top result: AndyQ/NFCPassportReader (MIT, 864 stars) - NFCPassportReader for iOS 13
- Second result: awaseem/foqos (MIT, 847 stars) - lock apps behind NFC tag tap
- Query "ndef language:swift" returned 19 total results
- Top NDEF result: Exxili/capacitor-nfc (None license, 20 stars) - CapacitorJS NFC plugin
- Query "corenfc language:swift stars:>3" returned 21 total results
- treastrain/TRETJapanNFCReader appears in both nfc and corenfc queries (MIT, 486 stars)

## Concepts
- NFC
- CoreNFC
- NDEF
- Swift
- iOS
- GitHub repository search

## Files
- `/tmp/nfc_search.py`

_Importance: 3 · Confidence: 1_
