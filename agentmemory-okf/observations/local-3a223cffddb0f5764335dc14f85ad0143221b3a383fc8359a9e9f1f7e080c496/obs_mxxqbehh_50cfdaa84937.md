---
type: CommandRun
title: Himalaya Gmail envelope list executed via terminal
description: Ran himalaya envelope list --account gmail --page-size 20 to view recent Gmail messages
resource: agentmemory://observation/obs_mxxqbehh_50cfdaa84937
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T20:30:13.013000+00:00
source: agentmemory
session_id: local-3a223cffddb0f5764335dc14f85ad0143221b3a383fc8359a9e9f1f7e080c496
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list the 20 most recent Gmail envelopes using the himalaya email CLI. The command completed successfully in 715ms, returning a table of message metadata including IDs, flags, subjects, senders, dates, and sizes. The inbox contains several Re: Hermes Agent replies alongside emails from Google, Nextdoor, and payment services.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | tail -40
- Status: ok; duration: 715ms; no error
- Task ID: cron:4146a8cc1cca:879fb1224e554b379b7a1e4b9cbf422b; tool call ID: call_d50ad2dcd2c00aad5fc6da1a
- Output shows Gmail envelopes including multiple Re: Hermes Agent threads from davec@mac.com
- Other senders include Google AI Studio, Nextdoor Local News, Link, Trending on Nextdoor, Google Payments
- Message IDs range from 114846 to 114860 with dates on 2026-12-21

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

_Importance: 4 · Confidence: 1_
