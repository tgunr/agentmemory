---
type: CommandRun
title: Checked OpenWarp app symlink and version
description: Terminal command inspected /Applications/openwarp and ran its version flag
resource: agentmemory://observation/obs_mug0hdh9_0dc91823e815
tags: ["macOS app symlink", "OpenWarp CLI", "version reporting", "commandrun"]
timestamp: 2026-09-24T20:55:49.627088+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

The terminal check confirmed that /Applications/openwarp points to the OpenWarp macOS executable. The version command executed successfully but reported an unknown Oz version, which may affect version-dependent behavior.

## Facts
- /Applications/openwarp is a symlink to /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- The command exited with code 0 and produced no error
- Running /Applications/openwarp --version returned "Oz <unknown>"

## Concepts
- macOS app symlink
- OpenWarp CLI
- version reporting

## Files
- `/Applications/openwarp`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 2 · Confidence: 1_
