---
type: CommandRun
title: Listed media directories and searched for rockin/jukebox artwork files
description: Terminal command inventorying /alpha/media and searching *rockin* across alpha/home/tank
resource: agentmemory://observation/obs_mxyt1tv6_368dade0741e
tags: ["file system inventory", "find command pattern matching", "Audible AAX audiobook files", "media directory management", "commandrun"]
timestamp: 2026-12-22T14:34:31.410887+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

An exploratory terminal command inventoried four media directories under /alpha/media and searched for artwork/files named rockin or jukebox across several mount points. The listing revealed large Audible audiobook collections in .aax/.aa format but no visible artwork matches before truncation. This appears to be reconnaissance for organizing or tagging media content.

## Facts
- Command completed in 931ms with status ok and no error
- Listed /alpha/media/newmusic (contains .archive.txt only), /alpha/media/aax (~14.3GB of .aax/.aa audiobooks), /alpha/media/downloads (~10.8GB of .aax files), /alpha/media/import (not shown in output)
- Searched for files matching *iname "*rockin*"* up to maxdepth 3 under /alpha/media/newmusic, /alpha/media/aax, /alpha/media/downloads, /home/davec, and /tank
- Output was truncated; no visible rockin/jukebox matches in the shown portion
- Media directories owned by plex:plex; audiobook files mostly owned by davec:davec or davec:plex
- Files are in Audible .aax and legacy .aa formats, ranging from tens of MB to over 600MB each

## Concepts
- file system inventory
- find command pattern matching
- Audible AAX audiobook files
- media directory management

## Files
- `/alpha/media/newmusic`
- `/alpha/media/aax`
- `/alpha/media/downloads`
- `/alpha/media/import`
- `/home/davec`
- `/tank`

_Importance: 3 · Confidence: 1_
