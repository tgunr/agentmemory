---
type: CommandRun
title: Himalaya email list filtered by date via terminal
description: Extracted emails from Dec 19-21, 2026 using himalaya CLI and Python parser
resource: agentmemory://observation/obs_mxwu6rgx_76192b47bedc
tags: ["himalaya CLI", "email envelope listing", "shell piping", "Python stdin parsing", "cron task", "commandrun"]
timestamp: 2026-12-21T05:30:48.849966+00:00
source: agentmemory
session_id: local-ac6f5867aba4826a3ed0181816cae0bf0621841bf0fa60203b1460c9961a81ba
importance: 4
confidence: 1
---
# Summary

A terminal command executed the himalaya CLI to list email envelopes from the default account, piping results through a Python filter that extracted messages dated 2026-12-19 or later. The command completed successfully in 1497ms and returned approximately 30 email records with dates, senders, subjects, and message IDs, primarily from December 20-21, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100
- Output piped to Python script filtering rows containing '┆' with date >= 2026-12-19
- Duration: 1497ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:793c21ccb0b04636afb64fe07bbda2fc
- Tool call ID: call_b65c235649fb4e612b171eb0
- Output includes ~30 email records with dates, senders, subjects, and message IDs
- Notable senders: Northridge Recommendation Posts, FedEx Delivery Manager, IMDb, USAA, Kickstarter, Product Hunt
- Visible email IDs range from 369797 to 369824

## Concepts
- himalaya CLI
- email envelope listing
- shell piping
- Python stdin parsing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
