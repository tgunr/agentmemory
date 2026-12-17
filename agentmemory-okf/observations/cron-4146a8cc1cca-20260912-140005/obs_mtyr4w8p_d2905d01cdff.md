---
type: CommandRun
title: List email envelopes via himalaya
description: Checking recent messages in the default account
resource: agentmemory://observation/obs_mtyr4w8p_d2905d01cdff
tags: ["CLI email client", "himalaya", "system monitoring alerts", "commandrun"]
timestamp: 2026-09-12T19:02:05.877193+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_140005
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the 10 most recent email envelopes using the himalaya CLI. The output shows various notifications, including critical system alerts from Netdata Cloud regarding web log metrics.

## Facts
- Command used: himalaya envelope list --account default -s 10
- Recent emails include security alerts from Google and Netdata Cloud alerts
- Netdata Cloud alerts indicate critical/warning status for Web log successful/bad requests on pve

## Concepts
- CLI email client
- himalaya
- system monitoring alerts

_Importance: 2 · Confidence: 1_
