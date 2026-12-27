---
type: CommandRun
title: Interrupted vitest test run in desktop app
description: Command exited with code 130 (interrupted)
resource: agentmemory://observation/obs_muo8sdxx_177d7c220a13
tags: ["vitest", "command interruption exit code 130", "test output filtering", "commandrun"]
timestamp: 2026-09-30T15:10:29.778324+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

A vitest test suite was launched in the Hermes desktop app directory to capture failing test names into /tmp/hermes-verify-mine.txt, but the command was interrupted before completion (exit code 130), so no results were produced.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- Command: ../../node_modules/.bin/vitest run piped through grep/sed/sort into /tmp/hermes-verify-mine.txt, then cat
- Filter: grep -E "^ FAIL", sed 's/ >.*//', sort -u to extract unique failing test names
- Exit code: 130 (command interrupted, typically SIGINT)
- Output: "[Command interrupted]"

## Concepts
- vitest
- command interruption exit code 130
- test output filtering

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `/tmp/hermes-verify-mine.txt`

_Importance: 3 · Confidence: 1_
