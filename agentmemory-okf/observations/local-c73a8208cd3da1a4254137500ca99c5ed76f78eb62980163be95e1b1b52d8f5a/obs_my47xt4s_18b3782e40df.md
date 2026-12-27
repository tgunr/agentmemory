---
type: CommandRun
title: Himalaya Gmail envelope list executed
description: Terminal command listing Gmail email envelopes
resource: agentmemory://observation/obs_my47xt4s_18b3782e40df
tags: ["himalaya CLI", "Gmail envelope listing", "email CLI tool", "commandrun"]
timestamp: 2026-12-26T09:30:08.956246+00:00
source: agentmemory
session_id: local-c73a8208cd3da1a4254137500ca99c5ed76f78eb62980163be95e1b1b52d8f5a
importance: 3
confidence: 1
---
# Summary

The terminal successfully executed a himalaya CLI command to list Gmail envelopes for the gmail account with page size 40. The output displays a table of recent emails, predominantly "Re: Hermes Agent" threads from davec@mac.com, alongside two Apple account security emails. This routine command execution completed in 882 ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40 2>&1 | tail -50
- Status: ok, duration: 882 ms, no error
- Task ID: cron:4146a8cc1cca:ba42e5fa84e04210ae92dff2502dd951
- Output table shows email IDs from at least 115056 to 115086
- Most messages are "Re: Hermes Agent" from davec@mac.com dated 2026-12-25 to 2026-12-26
- Two flagged emails (*) are Apple account password reset messages from Apple

## Concepts
- himalaya CLI
- Gmail envelope listing
- email CLI tool

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
