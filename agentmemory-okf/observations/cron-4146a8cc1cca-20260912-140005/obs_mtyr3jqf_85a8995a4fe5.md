---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email account for messages on 2026-09-12
resource: agentmemory://observation/obs_mtyr3jqf_85a8995a4fe5
tags: ["CLI email client", "system monitoring alerts", "himalaya", "Netdata Cloud", "commandrun"]
timestamp: 2026-09-12T19:01:03.008615+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_140005
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes via the Himalaya CLI for a specific date. The output reveals critical system alerts from Netdata Cloud regarding web log anomalies on a machine named 'pve'.

## Facts
- Command used: himalaya envelope list --account default -s 100 "date 2026-09-12"
- Retrieved 11 envelopes from the default account
- Contains Netdata Cloud alerts regarding web log errors (bad requests 100%, successful 0%) on 'pve'
- Contains security alerts from Google and various digests (Quora, Nextdoor, Meshy)

## Concepts
- CLI email client
- system monitoring alerts
- himalaya
- Netdata Cloud

_Importance: 3 · Confidence: 1_
