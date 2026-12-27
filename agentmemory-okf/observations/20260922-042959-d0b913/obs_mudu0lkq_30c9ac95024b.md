---
type: CommandRun
title: Probed installed OpenWarp app identity and disk artifacts
description: Ran terminal command dumping Info.plist, checkouts, binary strings, and mtime/size to /tmp/hermes-openwarp-probe.txt
resource: agentmemory://observation/obs_mudu0lkq_30c9ac95024b
tags: ["macOS app bundle Info.plist inspection", "binary string analysis", "OpenWarp / warp-oss", "commandrun"]
timestamp: 2026-09-23T08:19:16.916252+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a shell probe to inspect the installed OpenWarp application bundle, confirm its bundle identifier/version, locate other warp-related checkouts on disk, verify the binary contains 'openwarp' strings, and record the binary's modification time and size. Results were captured to /tmp/hermes-openwarp-probe.txt and printed, confirming a 0.1.0 build from 2026-05-18 with a 338 MB binary and a primary checkout under /Users/davec/Work/openwarp.

## Facts
- Installed app: OpenWarp, CFBundleIdentifier = dev.openwarp.OpenWarp, CFBundleExecutable = warp-oss
- CFBundleShortVersionString = 0.1.0, CFBundleVersion = 20260518.185731
- Warp checkout exists at /Users/davec/Work/openwarp
- Binary /Applications/OpenWarp.app/Contents/MacOS/warp-oss contains 131 occurrences of 'openwarp'
- Binary mtime = May 18 13:59:30 2026, size = 338150688 bytes
- Command output saved to /tmp/hermes-openwarp-probe.txt

## Concepts
- macOS app bundle Info.plist inspection
- binary string analysis
- OpenWarp / warp-oss

## Files
- `/Applications/OpenWarp.app/Contents/Info.plist`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `/tmp/hermes-openwarp-probe.txt`
- `/Users/davec/Work/openwarp`

_Importance: 5 · Confidence: 1_
