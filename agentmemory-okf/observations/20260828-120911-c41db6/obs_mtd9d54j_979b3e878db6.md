---
type: CommandRun
title: Click failed: coordinate outside window frame
description: computer_use click at [3350, 165] rejected by background delivery
resource: agentmemory://observation/obs_mtd9d54j_979b3e878db6
tags: ["computer use", "coordinate mapping", "foreground delivery", "window state", "commandrun"]
timestamp: 2026-08-28T18:01:27.856854+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A background click at [3350, 165] was refused because the resolved window-local point fell outside the target window's 1804×1409 pt frame. The tool advises re-reading coordinates from a fresh get_window_state screenshot and re-issuing with delivery_mode='foreground' (separate approval) if the pixel click fails.

## Facts
- Click attempted at coordinate [3350, 165]
- Resolved window-local point (3854.2, 189.8) pt lies outside window 14438's 1804×1409 pt frame
- Background delivery refused
- Verdict escalate: re-read coordinates from a fresh get_window_state screenshot, then re-issue with delivery_mode='foreground' if needed

## Concepts
- computer use
- coordinate mapping
- foreground delivery
- window state

_Importance: 3 · Confidence: 1_
