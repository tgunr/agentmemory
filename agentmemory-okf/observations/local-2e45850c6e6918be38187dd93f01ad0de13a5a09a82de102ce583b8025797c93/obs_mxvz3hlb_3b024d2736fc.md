---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran terminal command to list recent Gmail envelopes, filtered and truncated
resource: agentmemory://observation/obs_mxvz3hlb_3b024d2736fc
tags: ["himalaya CLI", "Gmail envelope listing", "email terminal client", "commandrun"]
timestamp: 2026-12-20T15:00:27.983952+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 4
confidence: 1
---
# Summary

The terminal ran a himalaya CLI command to list the most recent 50 Gmail envelopes, excluding any with "Re: Hermes Agent" in the subject and showing the last 50 results. The command succeeded in 729 ms, returning a formatted table of email metadata including IDs, senders, dates, and sizes for messages from sources like Quora, Apple, Microsoft, and Ollama.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 50 2>&1 | grep -v "Re: Hermes Agent" | tail -50
- Command completed successfully with status ok, duration 729 ms, no error message
- Output is a table of email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample subjects include Quora Digest, Microsoft Rewards, VoIP.ms Low Balance, Ollama Muse 30B, Apple account unlock, Shop sign-in code
- Filter excluded emails with subject containing "Re: Hermes Agent"

## Concepts
- himalaya CLI
- Gmail envelope listing
- email terminal client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
