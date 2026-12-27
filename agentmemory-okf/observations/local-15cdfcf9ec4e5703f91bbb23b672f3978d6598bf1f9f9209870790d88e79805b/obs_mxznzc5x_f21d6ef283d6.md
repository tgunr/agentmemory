---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran terminal command to enumerate recent Gmail message metadata
resource: agentmemory://observation/obs_mxznzc5x_f21d6ef283d6
tags: ["himalaya email CLI", "Gmail envelope listing", "shell pipeline", "commandrun"]
timestamp: 2026-12-23T05:00:23.253684+00:00
source: agentmemory
session_id: local-15cdfcf9ec4e5703f91bbb23b672f3978d6598bf1f9f9209870790d88e79805b
importance: 3
confidence: 1
---
# Summary

A terminal command queried the himalaya email client for the Gmail account envelope list, piping output through awk and head to display sender, timestamp, and size for recent messages. The command completed successfully in 709 ms with no errors, returning roughly 60 entries including personal mail and newsletters.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2&>1 | awk -F'┆' 'NR>4{print $4, $5, $6}' | head -60
- Status: ok, duration: 709 ms, error_message: null
- Task ID: cron:4146a8cc1cca:8ac0aadc09094807890012ae2aeec539
- Output lists sender, timestamp, and size for ~60 Gmail messages (e.g., davec@mac.com, Ground News, Quora Digest)

## Concepts
- himalaya email CLI
- Gmail envelope listing
- shell pipeline

_Importance: 3 · Confidence: 1_
