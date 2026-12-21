---
type: CommandRun
title: Himalaya envelope list returned no messages
description: Queried the default account's [Gmail]/All Mail mailbox after 2026-09-07T07:31:00Z
resource: agentmemory://observation/obs_mtr4tsdz_103e687f3c8b
tags: ["himalaya mail client", "envelope listing", "mailbox query", "commandrun"]
timestamp: 2026-09-07T11:03:12.883006+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_060022
importance: 2
confidence: 1
---
# Summary

A terminal command queried the himalaya mail client for envelopes in the default account's [Gmail]/All Mail mailbox, filtered by a timestamp and sorted by date descending. The command succeeded but returned no messages, suggesting no matching emails or a mailbox/query configuration issue.

## Facts
- Command used: himalaya envelope list -a default -o json -f '[Gmail]/All Mail' 'after 2026-09-07T07:31:00Z' order by date desc
- Command exited with code 0 but produced an empty output string
- Stderr was redirected to /dev/null, so no error details were captured

## Concepts
- himalaya mail client
- envelope listing
- mailbox query

_Importance: 2 · Confidence: 1_
