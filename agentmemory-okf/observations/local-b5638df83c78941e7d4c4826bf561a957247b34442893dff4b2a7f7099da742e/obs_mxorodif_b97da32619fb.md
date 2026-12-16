---
type: Error
title: Terminal command timeout
description: Disk usage scan in /Volumes/ai/agentmemory failed
resource: agentmemory://observation/obs_mxorodif_b97da32619fb
tags: ["command timeout", "disk usage", "du command", "error"]
timestamp: 2026-12-15T13:58:22.311956+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

An attempt to calculate disk usage for the agent memory directory failed because the command exceeded the 600s timeout limit. This suggests the directory is very large and requires a background process or a longer timeout to complete.

## Facts
- Command attempted to list directory sizes using 'du -sh' for all items in /Volumes/ai/agentmemory
- Command timed out after 600 seconds (exit code 124)
- The directory contains a large volume of data preventing a quick scan

## Concepts
- command timeout
- disk usage
- du command

## Files
- `/Volumes/ai/agentmemory`

_Importance: 3 · Confidence: 1_
