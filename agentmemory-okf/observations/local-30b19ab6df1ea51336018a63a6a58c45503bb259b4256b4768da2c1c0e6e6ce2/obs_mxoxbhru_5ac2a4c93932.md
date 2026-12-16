---
type: CommandRun
title: Search Himalaya envelopes
description: Executing search command via terminal
resource: agentmemory://observation/obs_mxoxbhru_5ac2a4c93932
tags: ["Himalaya CLI", "envelope search", "commandrun"]
timestamp: 2026-12-15T16:36:19.002869+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 2
confidence: 1
---
# Summary

The user executed a search for Himalaya envelopes sent from "mac.com" using the command line interface. The search returned an empty list, indicating no matching envelopes exist in the default account.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "from mac.com"
- Result: No envelopes found matching the criteria
- Exit code: 0

## Concepts
- Himalaya CLI
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
