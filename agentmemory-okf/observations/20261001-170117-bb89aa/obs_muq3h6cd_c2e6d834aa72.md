---
type: file_write
title: Create NFC maintenance check script
description: Python helper to compare OSS NFC libraries via GitHub API
resource: agentmemory://observation/obs_muq3h6cd_c2e6d834aa72
tags: ["GitHub REST API", "Python urllib", "NDEF", "NFC library", "repository maintenance metrics", "open source license", "file_write"]
timestamp: 2026-10-01T22:17:20.986905+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 4
confidence: 1
---
# Summary

A Python script was created to gather maintenance metadata for open-source NFC libraries and screen them for NDEF writing capability and app readiness. The script uses the GitHub API and includes a README inspection of SwiftNFC. It was written successfully and passed lint checks.

## Facts
- Script /tmp/nfc_maint.py queries the GitHub REST API with urllib, using Accept application/vnd.github+json and User-Agent hermes-research, with a 30-second timeout.
- It evaluates candidate NDEF-capable NFC libraries including 1998code/SwiftNFC, yanngodeau/SimplyNFC, kevinbrewster/TagWallet, janlionly/NFCReaderWriter, tattn/NFCReader, memfrag/NFCTag, Mylittleswift/NFC_app, swiftingio/NFCWriter, and nfcim/nfsee; SimplyNFC appears twice but is deduplicated by dict.fromkeys.
- For each repository it prints star count, SPDX license ID, pushed_at date, open issue count, archived flag, and release count, sleeping 2 seconds between requests to avoid rate limits.
- It also fetches the SwiftNFC README as base64 and prints the first 2200 characters to check NDEF write support and whether it is a real app.
- Write result: 1538 bytes, verified true, lint status ok.

## Concepts
- GitHub REST API
- Python urllib
- NDEF
- NFC library
- repository maintenance metrics
- open source license

## Files
- `/tmp/nfc_maint.py`
- `/private/tmp/nfc_maint.py`

_Importance: 4 · Confidence: 1_
