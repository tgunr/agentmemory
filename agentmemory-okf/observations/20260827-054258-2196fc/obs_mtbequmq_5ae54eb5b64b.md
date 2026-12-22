---
type: CommandRun
title: Search for hermes package directories timed out
description: Filesystem search across multiple base paths exceeded 60s limit
resource: agentmemory://observation/obs_mtbequmq_5ae54eb5b64b
tags: ["Python site-packages discovery", "filesystem find command timeout", "hermes package location", "commandrun"]
timestamp: 2026-08-27T10:56:32.941369+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 2
confidence: 1
---
# Summary

A broad filesystem search for Python site-packages directories named "hermes" was run across multiple conda/pyenv/homebrew locations and a full root scan, but it exceeded the 60-second foreground timeout and returned no results. The search needs to be re-run with a higher timeout or in the background to complete.

## Facts
- Command searched for directories named "hermes" under "*site-packages*" across /opt/homebrew/Caskroom/miniconda, /Users/davec/.pyenv, /usr/local, /opt/homebrew, ~/miniconda3, /Users/davec/MCP_Local, and a full / search with maxdepth 9
- Command timed out after 60 seconds with exit code 124
- No hermes package directory results were returned before the timeout
- Hint suggested raising timeout= (foreground max 600s) or using background=true with notify_on_complete=true

## Concepts
- Python site-packages discovery
- filesystem find command timeout
- hermes package location

## Files
- `/opt/homebrew/Caskroom/miniconda`
- `/Users/davec/.pyenv`
- `/usr/local`
- `/opt/homebrew`
- `/Users/davec/miniconda3`
- `/Users/davec/MCP_Local`

_Importance: 2 · Confidence: 1_
