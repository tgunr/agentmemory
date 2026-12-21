---
type: CommandRun
title: Himalaya Gmail envelope search for emails after 2026-12-18
description: Ran himalaya CLI to list Gmail envelopes newer than 2026-12-18
resource: agentmemory://observation/obs_mxwd1h6t_1681ae2b2dfe
tags: ["himalaya CLI", "email envelope search", "Gmail", "commandrun"]
timestamp: 2026-12-20T21:30:48.773984+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to search Gmail envelope headers for messages after 2026-12-18, returning a page of recent emails with sender, subject, date, and size metadata. The command completed successfully in 1076 ms with no errors, and output was truncated to the last 40 lines via tail.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 40 "after 2026-12-18" 2>&1 | tail -40
- Status: ok, duration 1076 ms, no error, task ID cron:4146a8cc1cca:9087f7f368184902b37cf4d325696bfc
- Output includes email IDs 114812 through ~114799 with subjects, senders (MyMiniFactory, davec@mac.com, Kilo Code, etc.), timestamps, and sizes

## Concepts
- himalaya CLI
- email envelope search
- Gmail

_Importance: 3 · Confidence: 1_
