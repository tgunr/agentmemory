---
type: CommandRun
title: Resolved macOS Music app bookmarks for media folder and library
description: Remote terminal check on mini.local inspected Music app preference plist and bookmarks
resource: agentmemory://observation/obs_my1i08o2_19ee3b7a7a36
tags: ["macOS Music library", "URL bookmarks", "plistlib", "Swift URL resolvingBookmarkData", "commandrun"]
timestamp: 2026-12-24T11:48:40.034783+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A remote terminal command inspected the Music app preference plist on mini.local and decoded stored bookmarks for the media folder and library. Both bookmarks resolved successfully and were not stale, confirming the expected paths for Music media and library files.

## Facts
- Read /Users/davec/Library/Preferences/com.apple.Music.plist with python3 plistlib over SSH to mini.local.
- media-folder-url is file:///Users/davec/Music/Music/Media.localized/ and media-folder-bookmark is 956 bytes.
- library-url is file:///Users/davec/Music/Music/Music%20Library.musiclibrary/ and library-bookmark is 980 bytes.
- Swift resolved media-folder-bookmark to /Users/davec/Music/Music/Media.localized with stale=false.
- Swift resolved library-bookmark to /Users/davec/Music/Music/Music Library.musiclibrary with stale=false.

## Concepts
- macOS Music library
- URL bookmarks
- plistlib
- Swift URL resolvingBookmarkData

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`
- `/tmp/media-folder-bookmark.bin`
- `/tmp/library-bookmark.bin`
- `/tmp/hermes_bm.swift`

_Importance: 4 · Confidence: 1_
