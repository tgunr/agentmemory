---
type: CommandRun
title: Git show commit a6bd2ef for Freefall 0.2.0 release
description: terminal command in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxbj53u_f30cdb2492f6
tags: ["git commit", "Freefall 0.2.0 release", "downloaded-script gate", "macOS 27.3 SDK", "release notes", "commandrun"]
timestamp: 2026-12-21T13:36:19.866282+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command inspected git commit a6bd2ef in the Freefall repository, revealing the v0.2.0 release notes covering safety gates for downloaded scripts, voice/Live fixes, macOS SDK 27.3 compatibility, Windows per-app notes, and release documentation. The command also attempted to show a unified diff for app/Sources/FreefallApp/AppState.swift but the output was truncated before displaying the actual source changes.

## Facts
- Commit a6bd2ef7f8ec3f9546e16b10a73d0e1864678286 authored by Walid Boulanouar on Tue Dec 15 20:54:25 2026 +0000
- Commit message: "Freefall 0.2.0 release: downloaded-script gate, voice and Live fixes, Windows and Linux previews, release notes"
- Safety: gate denies downloaded script execution through $(...), <(...), a shell wrapper, or a later pipe, not only `curl x | sh`
- Mac: builds with Command Line Tools on macOS 27.3 SDK (#386); flagsChanged event with no modifier change no longer stops a run (#371)
- Windows: per-app notes take a file lock and retry rename/delete; gate and hold tests run as the platform they name
- Site/release: release notes in docs/release-notes; README and site describe Windows and Linux as preview
- Command also requested diff -U6 for app/Sources/FreefallApp/AppState.swift but output was truncated before the diff body
- Repository path: /Users/davec/Work/freefall

## Concepts
- git commit
- Freefall 0.2.0 release
- downloaded-script gate
- macOS 27.3 SDK
- release notes

## Files
- `/Users/davec/Work/freefall`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 4 · Confidence: 1_
