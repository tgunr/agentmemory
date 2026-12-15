---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with invalid --output flag
resource: agentmemory://observation/obs_mxoi4bxk_161c513511b6
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T09:30:50.600757+00:00
source: agentmemory
session_id: local-19f276f14c7daf28f9aaa6ed833c2e8e391aef98c6469c733d6f749d059ad13f
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed because the --output flag is not supported by the envelope list subcommand. The user needs to revise the command to follow the correct usage pattern provided in the error message.

## Facts
- Command executed: himalaya envelope list --account default --page-size 20 --output json
- Error: unexpected argument '--output' found
- Valid usage: himalaya envelope list --account <NAME> --page-size <N>

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
