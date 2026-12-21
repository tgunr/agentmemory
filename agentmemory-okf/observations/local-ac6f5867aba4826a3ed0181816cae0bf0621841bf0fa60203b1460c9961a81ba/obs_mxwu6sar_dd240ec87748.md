---
type: CommandRun
title: Himalaya Gmail envelope list filtered by date
description: Terminal command listing Gmail envelopes from 2026-12-19 onward
resource: agentmemory://observation/obs_mxwu6sar_dd240ec87748
tags: ["Himalaya CLI", "Gmail envelope list", "shell pipeline", "Python stdin filtering", "commandrun"]
timestamp: 2026-12-21T05:30:49.923321+00:00
source: agentmemory
session_id: local-ac6f5867aba4826a3ed0181816cae0bf0621841bf0fa60203b1460c9961a81ba
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail envelopes for the gmail account, then filtered via Python to show only messages from 2026-12-19 and 2026-12-20. The output reveals a dense thread of "Re: Hermes Agent" emails from davec@mac.com alongside assorted newsletters and service notifications. The command completed successfully with no errors in 1016ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 100 piped through Python filter
- Filter: only emails with date >= 2026-12-19, header rows skipped
- Output format: date | flag | sender | subject (truncated) | recipient (truncated) | id
- Status: ok, no error, duration 1016ms
- Task ID: cron:4146a8cc1cca:793c21ccb0b04636afb64fe07bbda2fc
- Many "Re: Hermes Agent" emails from davec@mac.com (IDs ~114783-114818)
- Other senders include Nextdoor, Quora Digest, MyMiniFactory, Kilo Code, History, Microsoft Rewards, VoIP.ms, Harvey Tools

## Concepts
- Himalaya CLI
- Gmail envelope list
- shell pipeline
- Python stdin filtering

_Importance: 4 · Confidence: 1_
