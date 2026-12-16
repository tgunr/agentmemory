---
type: CommandRun
title: Search email envelopes via Himalaya
description: Querying Himalaya CLI for emails dated 2026-12-14
resource: agentmemory://observation/obs_mxox8he6_623c9e6cc02c
tags: ["email envelope search", "Himalaya CLI", "JSON output parsing", "commandrun"]
timestamp: 2026-12-15T16:33:58.542470+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for email envelopes received on 2026-12-14. This provides a list of message IDs, subjects, senders, and timestamps for that specific date.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 --json "date 2026-12-14"
- Retrieved multiple envelopes including subjects: "Hundreds of papers use random numbers", "Sign in to Nous Research", and "Order #AD1314 confirmed"
- Output format is JSON

## Concepts
- email envelope search
- Himalaya CLI
- JSON output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
