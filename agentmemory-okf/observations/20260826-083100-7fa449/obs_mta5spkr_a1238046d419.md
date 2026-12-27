---
type: CommandRun
title: List running processes for selected utility apps
description: Filtered ps output for app process names
resource: agentmemory://observation/obs_mta5spkr_a1238046d419
tags: ["macOS process inspection", "ps command", "commandrun"]
timestamp: 2026-08-26T13:58:17.208904+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A ps listing filtered by app-name patterns revealed the currently running helper processes for several macOS utility apps, confirming which of the queried tools are active. No processes matched Google, CleanShot, or DriveFS.

## Facts
- Command: ps -eo pid,comm filtered by grep for Google, CleanShot, ScreenFloat, Dropzone, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste, DriveFS
- Active processes found for Raycast, Hazel, ScreenFloat, PopClip, Paletro, Supercharge, Dropzone, Typinator, and Paste
- No matching processes found for Google, CleanShot, or DriveFS
- PIDs include 1116 (RaycastAppIntents), 1275/1287 (Hazel helpers), 1310/1355 (ScreenFloat), 1320/1654 (PopClip), 1334 (Paletro-setapp), 1335 (Supercharge), 1336 (Dropzone 5), 1353 (Typinator), 1362 (Paste), 89381 (HazelFinderSyncExtension)

## Concepts
- macOS process inspection
- ps command

_Importance: 2 · Confidence: 1_
