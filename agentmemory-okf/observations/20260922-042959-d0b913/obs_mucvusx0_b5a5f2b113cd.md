---
type: CommandRun
title: Searched openwarp for set_resizeable and resizable patterns
description: Ran grep for set_resizeable and resizable:false/with_resizable patterns in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mucvusx0_b5a5f2b113cd
tags: ["window resizing", "set_resizeable", "GUI window properties", "commandrun"]
timestamp: 2026-09-22T16:22:59.549308+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Searched the openwarp codebase for any definition or usage of set_resizeable and related window-resizable patterns. No matches were found, indicating these APIs do not exist in the current codebase (at least not in the searched file types outside target/).

## Facts
- Command ran in /Users/davec/Work/openwarp
- grep for "set_resizeable" in *.rs, *.m, *.h returned no matches
- grep for "resizable: false", "with_resizable(false)", "Resizeable::No", "resizeable: false", "is_resizable" in *.rs returned no matches
- Both searches excluded the target/ directory

## Concepts
- window resizing
- set_resizeable
- GUI window properties

## Files
- `/Users/davec/Work/openwarp`

_Importance: 2 · Confidence: 1_
