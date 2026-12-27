---
type: CommandRun
title: Investigated iTunes Music directory extended attributes and Finder flags
description: Compared Music vs Apple Music directories on external volume
resource: agentmemory://observation/obs_my21bis7_aa9e6e05c8ad
tags: ["macOS extended attributes", "Finder flags", "iTunes library", "ls -lO@", "mdls", "commandrun"]
timestamp: 2026-12-24T20:49:19.063990+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to investigate differences in extended attributes and Finder flags between iTunes library directories on an external volume. The key finding is that the 5th Dimension directory is missing the @ extended attribute marker in the Apple Music directory while it has one in the Music directory, suggesting a potential attribute synchronization or copying issue between the two library locations.

## Facts
- Command ran in /Volumes/alpha/media/itunes/Media.localized with duration 1883ms, status ok
- Used ls -lO to list Music/5th Dimension, Music/Susan Boyle, Music/2 Unlimited, Music, and Apple Music directories
- 5th Dimension lacks extended attributes (@) in Apple Music (drwx------) but has them in Music (drwx------@)
- Most other directories in Apple Music show @ extended attributes; 5th Dimension is an exception
- Ran ls -lO@ on Music/5th Dimension and mdls -name kMDItemFSFinderFlags to inspect Finder flags
- Checked for running Music or iTunes processes via ps aux

## Concepts
- macOS extended attributes
- Finder flags
- iTunes library
- ls -lO@
- mdls

## Files
- `/Volumes/alpha/media/itunes/Media.localized`

_Importance: 4 · Confidence: 1_
