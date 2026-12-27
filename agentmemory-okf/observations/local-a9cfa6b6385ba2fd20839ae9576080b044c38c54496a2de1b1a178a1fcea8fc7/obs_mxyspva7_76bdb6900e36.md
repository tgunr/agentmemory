---
type: CommandRun
title: Terminal search for Rockin Jukebox timed out after 120s
description: macOS mdfind and find command executed on user device
resource: agentmemory://observation/obs_mxyspva7_76bdb6900e36
tags: ["file search", "macOS mdfind", "Spotlight search", "command timeout", "commandrun"]
timestamp: 2026-12-22T14:25:13.375575+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command searched for "Rockin Jukebox" using mdfind and find on a macOS system. mdfind quickly returned a single match under Apple Music media, but the recursive find across /Volumes and /Users/davec exceeded the 120s timeout and was terminated with exit code 124.

## Facts
- Command: mdfind -name "Rockin Jukebox" and find /Volumes /Users/davec -maxdepth 6 -iname "*Rockin*Jukebox*" excluding /Library
- mdfind found one result: /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox
- find portion timed out after 120 seconds; exit code 124
- Tool: terminal, timeout set to 120s, device: user
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- file search
- macOS mdfind
- Spotlight search
- command timeout

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox`

_Importance: 3 · Confidence: 1_
