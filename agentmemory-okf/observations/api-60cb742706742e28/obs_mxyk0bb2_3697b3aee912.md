---
type: CommandRun
title: Read PopClip extensions plist on mini.local
description: SSH command listed enabled PopClip extensions on a remote macOS host
resource: agentmemory://observation/obs_mxyk0bb2_3697b3aee912
tags: ["PopClip extensions", "macOS property list", "SSH remote file read", "BatchMode SSH", "commandrun"]
timestamp: 2026-12-22T10:21:24.158720+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 2
confidence: 1
---
# Summary

The agent read the PopClip extensions configuration from the remote macOS host davec@mini.local. The command succeeded and revealed three enabled PopClip extensions: Notes, DevDocs, and Terminal. This identifies the installed extension set on that machine.

## Facts
- Ran an SSH command with timeout 8 and BatchMode=yes to davec@mini.local, catting /Users/davec/Library/Application Support/PopClip/Extensions/Extensions.plist and piping output through head -60.
- Command exited with code 0 and returned a valid XML property list.
- The Installed Extensions array contains three enabled extensions: Notes (com.pilotmoon.popclip.extension.notes; package @s9zv38.com.pilotmoon.popclip.extension.notes.popclipext), DevDocs (com.pilotmoon.popclip.extension.devdocs; package @7a4gkr.com.pilotmoon.popclip.extension.devdocs.popclipext), and Terminal (com.pilotmoon.popclip.extension.rtc; package @8jj623.com.pilotmoon.popclip.extension.rtc.popclipext).
- The plist Version key has integer value 1.

## Concepts
- PopClip extensions
- macOS property list
- SSH remote file read
- BatchMode SSH

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/Extensions.plist`

_Importance: 2 · Confidence: 1_
