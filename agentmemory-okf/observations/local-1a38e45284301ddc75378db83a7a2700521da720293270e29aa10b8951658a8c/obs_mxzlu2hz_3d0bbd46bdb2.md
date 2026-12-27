---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Terminal command listing default account email envelopes
resource: agentmemory://observation/obs_mxzlu2hz_3d0bbd46bdb2
tags: ["himalaya CLI", "email envelope list", "cron job monitoring", "commandrun"]
timestamp: 2026-12-23T04:00:18.215299+00:00
source: agentmemory
session_id: local-1a38e45284301ddc75378db83a7a2700521da720293270e29aa10b8951658a8c
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes for the default account with a page size of 60. The output displayed recent messages including automated cron job notifications, security alerts, newsletters, and shipping confirmations, showing routine inbox enumeration.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 2>&1 | head -80
- Command completed successfully with status ok and no error
- Duration: 1499ms
- Output includes cron syncoid-runner jobs, Smithery security notice, Klarna, Houston Chronicle, Amazon shipping, and political emails
- Task ID: cron:4146a8cc1cca:0409455651fa42d08ab02f8377307b22

## Concepts
- himalaya CLI
- email envelope list
- cron job monitoring

_Importance: 3 · Confidence: 1_
