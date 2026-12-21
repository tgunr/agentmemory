---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing recent Gmail messages
resource: agentmemory://observation/obs_mxw8qh8q_ff11d78c3558
tags: ["email CLI", "himalaya", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-20T19:30:17.162937+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail email envelopes, retrieving 30 recent messages in 747 milliseconds. The output displays email IDs, flags, subjects, senders, dates, and sizes without errors. Notable items include a Kilo Code receipt and multiple Hermes Agent reply threads.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2>&1 | head -60
- Duration: 747 ms
- Status: ok, error_message: null, is_error: false
- Task ID: cron:4146a8cc1cca:b31d079ce3a041ecb876d56218d2bfe7
- Tool call ID: call_8444f4e76cf3a5422919c2ae
- Output includes email ID 114809 "Your receipt from Kilo Code #2133-2168" (123.54 KiB)
- Multiple "Re: Hermes Agent" emails from davec@mac.com are present

## Concepts
- email CLI
- himalaya
- Gmail envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
