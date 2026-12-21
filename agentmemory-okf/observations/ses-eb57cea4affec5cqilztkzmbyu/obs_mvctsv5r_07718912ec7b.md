---
type: CommandRun
title: Bash command searches macOS icon services cache directories
description: Tool: bash | callID: call_00_0na7wxexigvkq16dqle50sj0
resource: agentmemory://observation/obs_mvctsv5r_07718912ec7b
tags: ["macOS file system", "icon services cache", "bash command execution", "commandrun"]
timestamp: 2026-10-17T20:05:12.253Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 2
confidence: 1
---
# Summary

A bash command was executed to locate macOS icon services cache/store directories across multiple system paths. The command combined ls, for loops, and find to discover iconservices-related files, likely for debugging, cleanup, or investigation purposes.

## Facts
- Command searched for com.apple.iconservices.store and com.apple.iconservices directories
- Searched locations include /private/var/folders, ~/Library/Caches, and /Library/Caches
- Used find command to locate iconservices-related items under /private/var/folders/hl
- Listed C directory contents under /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/C/

## Concepts
- macOS file system
- icon services cache
- bash command execution

## Files
- `/private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/C/`
- `/private/var/folders/*/*/C/com.apple.iconservices.store`
- `~/Library/Caches/com.apple.iconservices.store`
- `/Library/Caches/com.apple.iconservices.store`

_Importance: 2 · Confidence: 1_
