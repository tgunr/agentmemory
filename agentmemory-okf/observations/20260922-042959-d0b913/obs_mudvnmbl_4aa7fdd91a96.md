---
type: discovery
title: Inspect OpenWarp.app bundle contents
description: Terminal listing of macOS application package structure
resource: agentmemory://observation/obs_mudvnmbl_4aa7fdd91a96
tags: ["macOS app bundle", "OpenWarp", "application package inspection", "discovery"]
timestamp: 2026-09-23T09:05:10.591740+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the OpenWarp.app bundle on macOS, revealing the standard Contents structure with _CodeSignature, Info.plist, MacOS, PlugIns, and Resources, but no frameworks were listed. An SSH known-hosts warning for 192.168.88.7 also appeared in the output.

## Facts
- OpenWarp.app is installed at /Applications/OpenWarp.app
- Contents directory contains _CodeSignature, Info.plist, MacOS, PlugIns, and Resources
- Frameworks directory listing returned empty
- SSH known-hosts warning for 192.168.88.7 appeared in command output
- Command exited with code 0 and no errors

## Concepts
- macOS app bundle
- OpenWarp
- application package inspection

## Files
- `/Applications/OpenWarp.app/Contents/`

_Importance: 3 · Confidence: 1_
