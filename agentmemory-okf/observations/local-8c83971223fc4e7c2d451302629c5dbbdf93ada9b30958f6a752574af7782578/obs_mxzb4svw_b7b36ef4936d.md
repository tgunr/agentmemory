---
type: CommandRun
title: Himalaya email search returns zero results on two accounts
description: Terminal command searching himalaya envelope for emails after 2026-08-28
resource: agentmemory://observation/obs_mxzb4svw_b7b36ef4936d
tags: ["himalaya CLI", "email search", "command-line interface", "grep pipe", "commandrun"]
timestamp: 2026-12-22T23:00:43.196453+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya envelope searches against two email accounts (default and gmail) for messages after 2026-08-28, piping results through grep to count table rows. Both searches returned zero matches, causing grep to exit with code 1, which the hook reported as an error despite being documented as non-error behavior.

## Facts
- Tool: terminal, command ran in /tmp with duration 1080ms
- Command searched himalaya envelope on accounts "default" and "gmail" with query "after 2026-08-28", flags -s 100 -w 250
- Output piped through grep -c '┆' to count table result rows
- Both accounts returned 0 matches (output: "0\n0")
- Exit code 1 from grep due to no matches; system documented meaning as "No matches found (not an error)"
- Task ID: cron:4146a8cc1cca:ec49f56f761c4144bc36cbec6f75f0d0

## Concepts
- himalaya CLI
- email search
- command-line interface
- grep pipe

## Files
- `/tmp`

_Importance: 3 · Confidence: 1_
