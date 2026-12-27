---
type: CommandRun
title: Launch Obsidian into basic-memory vault and verify running
description: Open the vault via the obsidian URL scheme and check the process list after 2 seconds
resource: agentmemory://observation/obs_mtg1qdn4_b1ba2e398ced
tags: ["Obsidian", "basic-memory vault", "macOS", "obsidian URL scheme", "pgrep process verification", "commandrun"]
timestamp: 2026-08-30T16:51:07.018771+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

The agent launched Obsidian targeting the basic-memory vault at /Users/davec/basic-memory using the obsidian URL scheme. A post-launch process check confirmed Obsidian was running with PID 51444 and a GPU helper PID 51458. The command exited successfully.

## Facts
- Command launched Obsidian with an obsidian://open?path URL pointing to /Users/davec/basic-memory
- After a 2-second sleep, pgrep -fl "Obsidian.app" returned PID 51444 for /Applications/Obsidian.app/Contents/MacOS/Obsidian
- A second matching process, PID 51458, was an Obsidian Helper GPU process under /Applications/Obsidian.app/Contents/Frameworks/
- Command exit code was 0; the command was flagged and auto-approved by smart approval

## Concepts
- Obsidian
- basic-memory vault
- macOS
- obsidian URL scheme
- pgrep process verification

## Files
- `/Users/davec/basic-memory`
- `/Applications/Obsidian.app/Contents/MacOS/Obsidian`

_Importance: 3 · Confidence: 1_
