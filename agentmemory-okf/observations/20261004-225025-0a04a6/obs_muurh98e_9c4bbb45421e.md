---
type: file_write
title: Wrote launchd plist probe agent to /tmp
description: post_tool_call hook captured write_file operation
resource: agentmemory://observation/obs_muurh98e_9c4bbb45421e
tags: ["launchd plist", "macOS launch agent", "property list", "Python probe execution", "file_write"]
timestamp: 2026-10-05T04:40:20.220374+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A macOS launchd property list was written that automatically launches a Python probe script at load time, using a virtualenv interpreter and logging to /tmp. This configures a background verification/hijack probe that runs without user interaction once loaded by launchd.

## Facts
- Wrote 873-byte property list to /tmp/local.hermes.verify.hijack.plist (resolved to /private/tmp/local.hermes.verify.hijack.plist)
- plist Label is local.hermes.verify.hijack with RunAtLoad set to true
- ProgramArguments executes /bin/sh -c exec /Users/davec/.venv/bin/python3 /tmp/hermes-hijack-probe.py
- EnvironmentVariables set PROBE_OUT=/tmp/hermes-hijack-result.json and PATH including the venv and Homebrew dirs
- Standard output/error directed to /tmp/hermes-hijack.out.log and /tmp/hermes-hijack.err.log
- Write verified: true, directories created: true, lint skipped (no linter for .plist)

## Concepts
- launchd plist
- macOS launch agent
- property list
- Python probe execution

## Files
- `/tmp/local.hermes.verify.hijack.plist`
- `/private/tmp/local.hermes.verify.hijack.plist`

_Importance: 5 · Confidence: 1_
