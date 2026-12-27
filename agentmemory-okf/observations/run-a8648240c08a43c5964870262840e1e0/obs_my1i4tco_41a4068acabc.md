---
type: CommandRun
title: Inspected macOS Music library quarantine metadata
description: SSH diagnostic on mini.local for ~/Music/Music/Media.localized
resource: agentmemory://observation/obs_my1i4tco_41a4068acabc
tags: ["macOS Music library", "DS_Store", "extended attributes", "com.apple.quarantine", "property list plist", "SSH remote command", "commandrun"]
timestamp: 2026-12-24T11:52:13.464934+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A read-only SSH diagnostic inspected .DS_Store files, extended attributes, a Music subfolder, and a preferences plist under the local Music library. It found one .DS_Store in the Amos, Tori folder and reported a com.apple.quarantine xattr plus a small plist with a GUID and Layout Version 1. This helps assess whether Music library entries carry quarantine metadata or stale library structure.

## Facts
- SSH terminal command completed with exit_code 0 and no error.
- A maxdepth 3 find for .DS_Store under ~/Music/Music/Media.localized listed one file: /Users/davec/Music/Music/Media.localized/Music/Amos, Tori/.DS_Store, size 6148 bytes, modified Dec 24 03:29.
- xattr -l on ~/Music/Music/Media.localized/Music reported com.apple.quarantine with value 0086;00000000;com.apple.Music;.
- Listing /Users/davec/Music/Music/Media.localized/Music/Amos, Tori/ showed the same .DS_Store and a directory named to venus and back - venus orbiting.
- The XML plist at /Users/davec/Music/Music/Media.localized/.Media Preferences.plist contains GUID C80BB8C6-79EE-ACE6-359D-56B3EEC2F9F7 and Layout Version 1.

## Concepts
- macOS Music library
- DS_Store
- extended attributes
- com.apple.quarantine
- property list plist
- SSH remote command

## Files
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/.DS_Store`
- `/Users/davec/Music/Music/Media.localized/.Media Preferences.plist`

_Importance: 4 · Confidence: 1_
