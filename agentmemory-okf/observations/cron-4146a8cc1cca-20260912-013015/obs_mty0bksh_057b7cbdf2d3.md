---
type: CommandRun
title: List Himalaya email envelopes
description: Querying the default Himalaya account for recent messages
resource: agentmemory://observation/obs_mty0bksh_057b7cbdf2d3
tags: ["IMAP", "CLI email client", "system monitoring alerts", "himalaya", "commandrun"]
timestamp: 2026-09-12T06:31:27.996185+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_013015
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the 20 most recent email envelopes using the Himalaya CLI. The output reveals several system alerts and a failed CI/CD run, providing context on current environmental issues.

## Facts
- Command used: himalaya envelope list --account default -s 20
- Recent emails include system alerts from Netdata Cloud regarding high memory utilization (79.6% and 90.3%)
- Contains an error notification regarding [tgunr/hermes-agent] E2E install failure
- IMAP client warnings present regarding missing text and unsolicited responses (HIGHESTMODSEQ)

## Concepts
- IMAP
- CLI email client
- system monitoring alerts
- himalaya

_Importance: 2 · Confidence: 1_
