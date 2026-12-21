---
type: CommandRun
title: Ran nfc_maint.py to list NFC libraries and inspect SwiftNFC
description: Executed from /tmp, output truncated to 90 lines
resource: agentmemory://observation/obs_muq3hpqt_3eeaabd44984
tags: ["CoreNFC", "SwiftUI", "NDEF NFC read/write", "iOS app development", "SwiftNFC", "commandrun"]
timestamp: 2026-10-01T22:17:46.129637+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 5
confidence: 1
---
# Summary

Executed /tmp/nfc_maint.py to survey available NFC libraries. The output identified SwiftNFC as a maintained MIT-licensed SwiftUI/CoreNFC iOS application capable of reading and writing NDEF tags on iOS 14 and above, making it a relevant reference for NFC implementation.

## Facts
- Command: cd /tmp && python3 nfc_maint.py piped through head -90
- Listed 9 NFC GitHub repositories; top entry 1998code/SwiftNFC is MIT licensed with 89 stars and 8 releases
- SwiftNFC pushed 2025-11-14, 0 open issues, supports iOS 14+ tested on iOS 16
- SwiftNFC is a SwiftUI and CoreNFC app that reads and writes NDEF NFC tags
- Integration requires Near Field Communication Tag Reading capability and NFC Privacy usage key in Info.plist
- Exit code 0, no errors

## Concepts
- CoreNFC
- SwiftUI
- NDEF NFC read/write
- iOS app development
- SwiftNFC

## Files
- `/tmp/nfc_maint.py`

_Importance: 5 · Confidence: 1_
