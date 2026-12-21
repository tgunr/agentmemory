---
type: Observation
title: Computer-use click failed: point outside window frame
description: Click at (2691, 823) refused; re-read coordinates from a fresh get_window_state screenshot
resource: agentmemory://observation/obs_mt31oxy6_348bf0684e3f
tags: ["computer_use GUI automation", "window-local vs screen coordinates", "get_window_state screenshot recalibration", "background delivery refusal", "observation"]
timestamp: 2026-08-21T14:28:59.738526+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 2
confidence: 1
---
# Summary

A GUI click at (2691, 823) was rejected by the computer-use layer because the resolved window-local point fell outside window 1310's 1906×1409 point frame, so the click was not delivered. The failure indicates stale or misaligned screen-to-window coordinate mapping rather than a target-element problem. Coordinates must be re-derived from a fresh get_window_state screenshot before retrying.

## Facts
- Click action requested at screen coordinate [2691, 823] returned ok: false.
- Engine mapped it to window-local point (3522.7, 1077.4), which lies outside window 1310's 1906×1409 pt frame.
- Background delivery was refused because the click is not within the window frame.
- Verdict was escalate; instruction given to re-read coordinates from a fresh get_window_state screenshot.

## Concepts
- computer_use GUI automation
- window-local vs screen coordinates
- get_window_state screenshot recalibration
- background delivery refusal

_Importance: 2 · Confidence: 1_
