---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran terminal command to list 40 gmail emails
resource: agentmemory://observation/obs_mxz4oud9_1f3337436ce8
tags: ["himalaya CLI", "email envelope listing", "Gmail", "commandrun"]
timestamp: 2026-12-22T20:00:20.925797+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list email envelopes from a Gmail account using the himalaya CLI client. The command succeeded in 672ms, returning a formatted table of recent emails dominated by Hermes Agent replies and including security and marketing notifications.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40
- Tool: terminal, status: ok, duration: 672ms
- Output table shows email IDs, flags, subjects, senders, dates, sizes
- Multiple "Re: Hermes Agent" emails from davec@mac.com
- Flagged emails include Termly privacy laws, Plex sign-in, Makera Christmas CNC Builds

## Concepts
- himalaya CLI
- email envelope listing
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
