---
type: CommandRun
title: himalaya envelope list failed: unexpected argument 'date'
description: Incorrect CLI syntax for date filtering
resource: agentmemory://observation/obs_my0cmko6_b69c4e06389c
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-23T16:30:18.150091+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 3
confidence: 1
---
# Summary

A cron job attempted to list email envelopes for 2026-12-23 using himalaya, but passed 'date' as a positional argument which the CLI does not accept. The command needs a different approach for date filtering, such as query parameters or flags supported by himalaya.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 date 2026-12-23
- Error: unexpected argument 'date' found
- Exit code: 0 (but error reported in output)
- himalaya envelope list does not accept 'date' as a positional argument

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 3 · Confidence: 1_
