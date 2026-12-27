---
type: CommandRun
title: Checked PopClip extensions plist on mini.local and pro.local
description: SSH diagnostic to locate PopClip Extensions/Extensions.plist on two macOS hosts
resource: agentmemory://observation/obs_mxyk06ux_f741393ba044
tags: ["PopClip extensions", "plist parsing with plutil", "SSH BatchMode", "macOS application support directory", "commandrun"]
timestamp: 2026-12-22T10:21:18.393196+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 2
confidence: 1
---
# Summary

A remote diagnostic loop queried two macOS hosts via SSH to locate the PopClip extension plist. Both hosts expose an Extensions/Extensions.plist file with differing sizes and modification dates, suggesting per-host extension configurations.

## Facts
- Command looped over hosts mini.local and pro.local, SSHing as davec with BatchMode=yes and a timeout of 8 seconds per host.
- mini.local: /Users/davec/Library/Application Support/PopClip/Extensions/Extensions.plist exists, 1199 bytes, owned by davec staff, dated Aug 1 11:31.
- pro.local: same path exists, 1215 bytes, owned by davec staff, dated Mar 2 2026.
- plutil inspection of ~/Library/Application Support/PopClip/Extensions.plist produced no output, while the Extensions/Extensions.plist file was present.

## Concepts
- PopClip extensions
- plist parsing with plutil
- SSH BatchMode
- macOS application support directory

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/Extensions.plist`

_Importance: 2 · Confidence: 1_
