---
type: CommandRun
title: himalaya envelope list rejected --offset flag
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxzhjtl0_32d938c86d53
tags: ["CLI argument validation", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T02:00:21.636284+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list Gmail envelopes using himalaya CLI with an --offset flag, but the envelope list subcommand does not support pagination via --offset. The command returned an argument error while exit_code remained 0, indicating the tool invocation itself succeeded but the underlying CLI rejected the flags.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40 --offset 30 2&1 | tail -45
- Error: unexpected argument '--offset' found
- Supported usage: himalaya envelope list --account <NAME> --page-size <N>
- Exit code was 0 despite the argument error
- Task ID: cron:4146a8cc1cca:afed89e2a10b4ed3827322d3e97ced9f

## Concepts
- CLI argument validation
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
