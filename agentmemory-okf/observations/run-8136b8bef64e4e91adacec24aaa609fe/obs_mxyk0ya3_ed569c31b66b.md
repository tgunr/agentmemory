---
type: CommandRun
title: Verified PopClip extension zip checksum and version
description: SSH check of mini.local and local attachment for Hermes.popclipext.zip
resource: agentmemory://observation/obs_mxyk0ya3_ed569c31b66b
tags: ["PopClip extension", "MD5 checksum verification", "SSH command", "macOS defaults", "commandrun"]
timestamp: 2026-12-22T10:21:53.931832+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 3
confidence: 1
---
# Summary

A command over SSH checked the PopClip extension zip on mini.local and the corresponding local kanban attachment. The checksums match, confirming the attachment is the same archive as the downloaded file. This supports using the attachment as the verified extension package.

## Facts
- Remote /Users/davec/Downloads/Hermes.popclipext.zip MD5 is 98881e8578851bc6aff73bb273c6d7b2.
- Local attachment /home/davec/.hermes/kanban/attachments/t_025d5325/Hermes.popclipext.zip has the same MD5.
- PopClip version is 2026.11 with bundle version 6285.
- Downloads contains an unzipped Hermes.popclipext directory and a 16062-byte zip dated Dec 19 14:48.
- PopClip preferences show enabled extensions including rtc, devdocs, and notes.
- The command completed successfully with exit code 0.

## Concepts
- PopClip extension
- MD5 checksum verification
- SSH command
- macOS defaults

## Files
- `/Users/davec/Downloads/Hermes.popclipext.zip`
- `/home/davec/.hermes/kanban/attachments/t_025d5325/Hermes.popclipext.zip`
- `/Applications/Setapp/PopClip.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
