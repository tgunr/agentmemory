---
type: CommandRun
title: Himalaya Gmail envelope search query parse error
description: Terminal command using himalaya CLI to search Gmail envelopes
resource: agentmemory://observation/obs_mxy24h24_2d9fa458ff29
tags: ["Himalaya CLI", "email search query syntax", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-22T02:00:45.148479+00:00
source: agentmemory
session_id: local-dd4b17c1edeb2a7c38c7daf44d07e704959de709cfae9e8a1732823bec1d7c21
importance: 3
confidence: 1
---
# Summary

A post_tool_call observation recorded a terminal invocation of the himalaya CLI searching Gmail envelopes. The date query "after 2026-12-21 19:00" was not accepted by himalaya's query parser, which requires spaces between filters or logical operators. Despite the CLI error, the outer command returned exit code 0 and the tool call reported success.

## Facts
- Tool: terminal; command ran /opt/homebrew/bin/himalaya envelope search --account gmail with query "after 2026-12-21 19:00"
- Himalaya rejected the query: cannot parse search emails query `after 2026-12-21 19:00`; expected space between filters, `and`, `or`, or end of input
- Command exit code was 0; tool call status ok with no error
- Task ID: cron:4146a8cc1cca:73833868a4ec4606a7d18b2c7e49323c; tool call ID: call_1af61aa4840a75fbd1061cc5
- Output was truncated via cut -c1-190 | head -40

## Concepts
- Himalaya CLI
- email search query syntax
- Gmail envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
