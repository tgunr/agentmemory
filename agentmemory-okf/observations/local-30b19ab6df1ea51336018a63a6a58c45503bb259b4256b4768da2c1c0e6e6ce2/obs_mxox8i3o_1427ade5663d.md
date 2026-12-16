---
type: CommandRun
title: Search Gmail Envelopes
description: Using himalaya CLI to query emails for 2026-12-15
resource: agentmemory://observation/obs_mxox8i3o_1427ade5663d
tags: ["CLI email search", "himalaya envelope search", "JSON output parsing", "commandrun"]
timestamp: 2026-12-15T16:33:59.460841+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command via the himalaya CLI to search for Gmail envelopes received on 2026-12-15. The command returned a JSON list of recent emails, providing context on recent communications.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 50 --json "date 2026-12-15"
- Retrieved multiple envelopes including subjects regarding Atlassian, Nextdoor, and Hermes Agent
- Email recipients include davec@polymicro.net and davec@carltontc.com

## Concepts
- CLI email search
- himalaya envelope search
- JSON output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
