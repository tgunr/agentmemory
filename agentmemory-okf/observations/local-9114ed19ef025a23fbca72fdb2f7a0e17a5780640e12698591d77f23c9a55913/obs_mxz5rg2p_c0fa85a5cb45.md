---
type: CommandRun
title: himalaya envelope list returns empty mailbox via cron
description: Terminal command executed as part of scheduled task cron:4146a8cc1cca
resource: agentmemory://observation/obs_mxz5rg2p_c0fa85a5cb45
tags: ["himalaya", "email envelope list", "cron job", "CLI mail client", "commandrun"]
timestamp: 2026-12-22T20:30:21.985149+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list email envelopes from the default account. The command completed successfully but returned an empty result set, showing only table headers with no messages. This appears to be a scheduled cron job checking mail.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100 piped through grep and head
- Exit code: 0, status: ok, duration: 1740ms, no error message
- Output contains table headers only (ID, FLAGS, SUBJECT, FROM, DATE, SIZE) with no email rows
- Task ID: cron:4146a8cc1cca:e0944cc3249b45048cf2ef67c5710852

## Concepts
- himalaya
- email envelope list
- cron job
- CLI mail client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
