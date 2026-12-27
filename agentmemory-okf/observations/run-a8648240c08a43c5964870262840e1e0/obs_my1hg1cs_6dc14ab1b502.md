---
type: discovery
title: Probed macOS Music app library paths and entitlements on mini.local
description: SSH terminal command inspected com.apple.Music.plist and the Music.app entitlements
resource: agentmemory://observation/obs_my1hg1cs_6dc14ab1b502
tags: ["Music Library.musiclibrary", "media-folder bookmark", "code signing entitlements", "plutil plist inspection", "SSH terminal", "discovery"]
timestamp: 2026-12-24T11:32:57.436256+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH session to mini.local was used to inspect the local Music app configuration and its code-signing entitlements. The results reveal the exact Music library and media folder locations plus the wide set of private Apple entitlements the app carries. This establishes the paths and permission surface likely relevant to whatever automation or integration is being built.

## Facts
- com.apple.Music.plist last modified 2026-12-24 05:26:20 at /Users/davec/Library/Preferences/com.apple.Music.plist
- library-url = file:///Users/davec/Music/Music/Music%20Library.musiclibrary/ backed by a 980-byte library-bookmark
- media-folder-url = file:///Users/davec/Music/Music/Media.localized/ backed by a 956-byte media-folder-bookmark
- Music.app entitlements include com.apple.private.applemediaservices, com.apple.private.ids.registration (values com.apple.private.alloy.amp.potluck and com.apple.private.alloy.itunes), com.apple.private.commerce (Accounts), com.apple.private.CoreAuthentication.SPI, com.apple.private.accounts.allaccounts, com.apple.itunesstored.private, com.apple.payment.all-access, com.apple.private.ids.session, and com.apple.amp.library.client
- Command output was truncated after the entitlements listing, so further keys were not captured

## Concepts
- Music Library.musiclibrary
- media-folder bookmark
- code signing entitlements
- plutil plist inspection
- SSH terminal

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`
- `/System/Applications/Music.app`

_Importance: 5 · Confidence: 1_
