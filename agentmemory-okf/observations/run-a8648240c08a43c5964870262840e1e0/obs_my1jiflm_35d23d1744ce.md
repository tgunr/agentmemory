---
type: CommandRun
title: SSH grep of Apple Music debug log reveals assertion failures
description: Ran on mini.local against /tmp/music_log_debug.txt
resource: agentmemory://observation/obs_my1jiflm_35d23d1744ce
tags: ["Apple Music", "AppleMediaServices", "amp.core", "assertion failure", "process assertion", "debug log analysis", "commandrun"]
timestamp: 2026-12-24T12:30:48.442454+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command run over SSH on mini.local searched the Apple Music debug log for AppleMediaServices and amp.core patterns. The output shows repeated assertion failures (error -54) around download file spec validation, a SQL database transaction process assertion failure, and metrics flush scheduling conflicts in the Music app.

## Facts
- Command executed via SSH on mini.local: grep -n -i -E "amp.core|amp.MediaServices|MSM|media folder|MediaFolder|computePath|fileSpec|FileSpec" /tmp/music_log_debug.txt | cut -c1-400 | head -60
- Command duration 640ms, status ok, no error
- Lines 402-405: repeated assertion failures "err == (-54)" in com.apple.amp.core:assertions for Music process 34799
- Line 406: assertion failure "(inItem->leaf.downloadFileSpecIsValid)"; line 407: "(err == noErr)"
- Line 534: com.apple.amp.MediaServices:SQL failed to acquire process assertion [database transaction]
- Line 551: AMSMetrics cannot schedule flush with style 1 because one is already pending

## Concepts
- Apple Music
- AppleMediaServices
- amp.core
- assertion failure
- process assertion
- debug log analysis

## Files
- `/tmp/music_log_debug.txt`

_Importance: 5 · Confidence: 1_
