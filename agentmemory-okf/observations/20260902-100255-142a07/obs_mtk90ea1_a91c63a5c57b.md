---
type: CommandRun
title: Parsed Apple Mail .emlx files from Sent mailbox
description: Python script extracted headers and bodies from 8 emlx files; headers returned None due to format mismatch
resource: agentmemory://observation/obs_mtk90ea1_a91c63a5c57b
tags: ["Apple Mail .emlx format parsing", "quoted-printable MIME decoding", "email plist wrapper", "commandrun"]
timestamp: 2026-09-02T15:25:56.422043+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A Python one-liner attempted to parse Apple Mail .emlx files to extract email headers and bodies. The header extraction failed (all None) because .emlx files begin with a binary plist wrapper, so searching for b'\n\n' did not locate the actual RFC822 message start. Body text was partially decoded from quoted-printable MIME parts, revealing support correspondence about eufyMake printer issues. The output was truncated before all 8 files were processed.

## Facts
- Command ran in ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent\ Messages.mbox
- 8 .emlx files targeted, including 208642.emlx, 208643.partial.emlx, 208677.emlx, 214581.emlx, 214580.emlx
- TO, DATE, and SUBJ headers all returned None for every file
- Header parsing failed because script searched for b'\n\n' but .emlx files contain an Apple plist prefix before the raw email
- Body extraction partially succeeded, showing quoted-printable encoded MIME parts
- Emails relate to eufyMake/anker printer support tickets (#ANKER-TNJ1980671855, #ANKER-TNX2919903278) and FedEx tracking 875078313072
- Output was truncated after 214580.emlx; files 214637.emlx, 214892.emlx, 217979.emlx results not shown

## Concepts
- Apple Mail .emlx format parsing
- quoted-printable MIME decoding
- email plist wrapper

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox`

_Importance: 5 · Confidence: 1_
