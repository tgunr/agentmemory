---
type: CommandRun
title: himalaya envelope list for Gmail account
description: Listed recent email envelopes via CLI
resource: agentmemory://observation/obs_mxw18cdh_1d178fc7c766
tags: ["himalaya email CLI", "envelope list", "Gmail", "commandrun"]
timestamp: 2026-12-20T16:00:13.733047+00:00
source: agentmemory
session_id: local-abf52527285f4224d61739664dba56a0e4615273a4cb009e14f8f3db2cffa32d
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya CLI to enumerate Gmail email envelopes with a page size of 40, piping output through head -60. The command completed successfully in 766ms, returning a table of recent messages from December 20, 2026 from various senders.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40 2>&1 | head -60
- Status: ok, duration 766ms, no error
- Task ID: cron:4146a8cc1cca:69935e74dae247e9a10d768e053ddea7
- Visible message IDs range from 114792 to 114805, all dated December 20, 2026
- Senders include History, davec@mac.com, Quora Suggested Spaces/Quora Digest, Microsoft Rewards, VoIP.ms

## Concepts
- himalaya email CLI
- envelope list
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
