---
type: CommandRun
title: himalaya Gmail envelope list via terminal
description: Listed 15 Gmail envelopes using himalaya CLI on Christmas 2026
resource: agentmemory://observation/obs_my39n8zm_df00f87c5e96
tags: ["himalaya CLI", "Gmail envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-25T17:30:09.346436+00:00
source: agentmemory
session_id: local-1e36cc02679216d8454b30a6dc688a90d78a7e3ec989fbba286098def1a96695
importance: 4
confidence: 1
---
# Summary

A terminal command ran himalaya to list the most recent 15 Gmail envelopes. The command succeeded with exit code 0 and returned a table of emails, dominated by "Re: Hermes Agent" threads from davec@mac.com alongside holiday messages and service notifications. This provides a snapshot of recent inbox activity on 2026-12-25.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15, output piped to head -40
- Status: ok, exit_code: 0, duration_ms: 1036, no error message
- 15 email envelopes returned, IDs ranging from 115034 to 115051
- Multiple "Re: Hermes Agent" emails from davec@mac.com (IDs 115034, 115035, 115037, 115038, 115040, 115041, 115042)
- Christmas-themed emails from Procolored and Internxt dated 2026-12-25
- VoIP.ms low balance alert (ID 115044) and Quota digest emails present

## Concepts
- himalaya CLI
- Gmail envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
