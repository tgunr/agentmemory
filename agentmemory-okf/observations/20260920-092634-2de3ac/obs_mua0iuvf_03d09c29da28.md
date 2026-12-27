---
type: CommandRun
title: Deep re-sign DXF Quick Look app and Quick Look extension
description: Verified codesign state before/after adhoc deep re-signing and checked pluginkit registration
resource: agentmemory://observation/obs_mua0iuvf_03d09c29da28
tags: ["macOS code signing", "Quick Look extension", "pluginkit", "adhoc signing", "codesign --deep", "commandrun"]
timestamp: 2026-09-20T16:10:21.769031+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Ran a deep adhoc re-sign of the DXF Quick Look app bundle to refresh code signatures on the main app and its Quick Look extension. Codesigning succeeded and changed hash counts and sealed resource file counts, but pluginkit still does not list the DXF extension, indicating the extension remains unregistered despite re-signing.

## Facts
- App path: /Users/davec/Applications/DXF Quick Look.app
- Extension path: Contents/PlugIns/DXFThumbnail.appex
- Before re-sign: extension CodeDirectory v=20400 size=505 flags=0x2(adhoc) hashes=5+7, Sealed Resources rules=13 files=0
- Command: codesign --sign - --force --deep on the app bundle; output: "replacing existing signature"
- After re-sign: extension CodeDirectory size=377 hashes=5+3, Sealed Resources rules=13 files=0; main app CodeDirectory size=335 hashes=4+3, Sealed Resources files=2
- pluginkit -m shows no DXF match after re-signing

## Concepts
- macOS code signing
- Quick Look extension
- pluginkit
- adhoc signing
- codesign --deep

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`

_Importance: 5 · Confidence: 1_
