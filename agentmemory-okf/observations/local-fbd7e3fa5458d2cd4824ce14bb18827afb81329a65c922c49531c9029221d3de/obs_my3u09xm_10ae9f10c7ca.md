---
type: CommandRun
title: himalaya Gmail envelope list executed
description: Listed 15 recent email envelopes from Gmail account via CLI
resource: agentmemory://observation/obs_my3u09xm_10ae9f10c7ca
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T03:00:09.418911+00:00
source: agentmemory
session_id: local-fbd7e3fa5458d2cd4824ce14bb18827afb81329a65c922c49531c9029221d3de
importance: 4
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list the most recent 15 Gmail envelopes. The command completed successfully with exit code 0, returning a table of email headers spanning Dec 25-26, 2026, including personal threads, security notifications, and promotional emails. This matters as it shows the agent is querying external email state via a local CLI tool.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Exit code 0, status ok, duration 709ms, no error
- 15 emails displayed with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" threads from davec@mac.com dated 2026-12-25
- Flagged emails include Apple password reset notices, Facebook login alert, and MyMiniFactory sale email
- One flagged email "The Daily Ground Dec 25th" from Ground News dated 2026-12-26 01:08+00:00

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
