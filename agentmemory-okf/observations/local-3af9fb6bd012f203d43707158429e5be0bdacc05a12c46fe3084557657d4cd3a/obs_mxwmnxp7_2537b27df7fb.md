---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 30
resource: agentmemory://observation/obs_mxwmnxp7_2537b27df7fb
tags: ["himalaya CLI email client", "Gmail envelope listing", "command line email", "commandrun"]
timestamp: 2026-12-21T02:00:13.147775+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 4
confidence: 1
---
# Summary

The agent ran the himalaya CLI to list email envelopes from a Gmail account, retrieving a page of messages. The command completed successfully in 1027 ms and returned a formatted table showing email metadata including subjects, senders, dates, and sizes, with several "Re: Hermes Agent" thread replies visible.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2>& | head -50
- Task ID: cron:4146a8cc1cca:d9df6dd7dcb64e35acd7497356721119
- Tool call ID: call_834d030a134a0891e97adc24
- Duration: 1027 ms, status: ok, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible emails include threads from davec@mac.com about "Re: Hermes Agent" and messages from Nextdoor, Quora Digest, MyMiniFactory, Kilo Code

## Concepts
- himalaya CLI email client
- Gmail envelope listing
- command line email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
