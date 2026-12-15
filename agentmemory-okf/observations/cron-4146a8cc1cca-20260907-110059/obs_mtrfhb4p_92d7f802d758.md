---
type: CommandRun
title: List Himalaya email envelopes
description: Executing command to list emails via himalaya CLI
resource: agentmemory://observation/obs_mtrfhb4p_92d7f802d758
tags: ["email client CLI", "himalaya", "JSON output", "commandrun"]
timestamp: 2026-09-07T16:01:26.420403+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_110059
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI tool. The results were successfully exported to a temporary JSON file for further processing.

## Facts
- Command executed: himalaya envelope list --account default --format json
- Output redirected to /tmp/email-list.json
- Exit code 0 indicates successful execution

## Concepts
- email client CLI
- himalaya
- JSON output

## Files
- `/tmp/email-list.json`

_Importance: 3 · Confidence: 1_
