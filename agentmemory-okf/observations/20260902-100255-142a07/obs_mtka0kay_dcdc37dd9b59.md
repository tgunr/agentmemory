---
type: file_write
title: Created scripts/read_emlx.py to decode Apple Mail .emlx messages
description: skill_manage wrote a Python utility for parsing .emlx MIME messages
resource: agentmemory://observation/obs_mtka0kay_dcdc37dd9b59
tags: ["Apple Mail .emlx parsing", "MIME email decoding", "quoted-printable", "plist tail removal", "file_write"]
timestamp: 2026-09-02T15:54:03.847495+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A Python script was written to decode Apple Mail .emlx files into readable subject/date/from/to plus body. It skips the leading byte-length preamble, uses the email module to parse the MIME portion, strips HTML and quoted-printable artifacts, and removes the Apple plist tail before printing.

## Facts
- File written: scripts/read_emlx.py
- Script name: apple-mail
- Parses Apple Mail .emlx format: byte-length preamble, MIME message, Apple plist tail
- Extracts Subject, Date, From, To headers and body text
- Strips HTML tags, unfolds quoted-printable encoding, drops plist tail from body
- Usage: python3 read_emlx.py <path-to-message.emlx>

## Concepts
- Apple Mail .emlx parsing
- MIME email decoding
- quoted-printable
- plist tail removal

## Files
- `scripts/read_emlx.py`

_Importance: 5 · Confidence: 1_
