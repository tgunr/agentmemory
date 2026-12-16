---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to inspect mailbox
resource: agentmemory://observation/obs_mtuac2w2_a20f9bf4f12b
tags: ["CLI email client", "himalaya", "system monitoring alerts", "Netdata Cloud", "commandrun"]
timestamp: 2026-09-09T16:00:42.910895+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_110009
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the most recent email envelopes using the himalaya CLI. This was likely done to check for recent system alerts or communications, revealing several Netdata Cloud monitoring notifications.

## Facts
- Command used: himalaya envelope list --account default
- Total of 10 recent envelopes displayed
- Includes several Netdata Cloud monitoring alerts regarding Web log metrics (successful, bad requests, redirects)
- Alerts include 'Raised to Warning' and 'Raised to Critical' statuses for 'pve' host

## Concepts
- CLI email client
- himalaya
- system monitoring alerts
- Netdata Cloud

_Importance: 2 · Confidence: 1_
