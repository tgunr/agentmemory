---
type: file_write
title: Wrote macOS launchd plist for Hermes probe
description: Created /tmp/local.hermes.verify.both.plist to run /tmp/hermes-both-probe.py via /bin/sh at load
resource: agentmemory://observation/obs_muuv20jn_5581a68ad838
tags: ["macOS launchd plist", "launch agent daemon", "hermes probe", "file_write"]
timestamp: 2026-10-05T06:20:27.585413+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A macOS launchd property list was written to /tmp/local.hermes.verify.both.plist to launch a Hermes verification probe script at load. The plist configures the Python interpreter path, output log files, result JSON path, and environment variables needed to execute /tmp/hermes-both-probe.py automatically.

## Facts
- Wrote 863 bytes to /tmp/local.hermes.verify.both.plist (resolved to /private/tmp/local.hermes.verify.both.plist)
- plist Label is local.hermes.verify.both with RunAtLoad set to true
- ProgramArguments execs /Users/davec/.venv/bin/python3 /tmp/hermes-both-probe.py via /bin/sh -c
- EnvironmentVariables set PROBE_OUT=/tmp/hermes-both-result.json and a custom PATH
- Standard output/error directed to /tmp/hermes-both.out.log and /tmp/hermes-both.err.log
- Write was verified; linting skipped for .plist files

## Concepts
- macOS launchd plist
- launch agent daemon
- hermes probe

## Files
- `/tmp/local.hermes.verify.both.plist`
- `/private/tmp/local.hermes.verify.both.plist`
- `/tmp/hermes-both-probe.py`
- `/tmp/hermes-both-result.json`
- `/tmp/hermes-both.out.log`
- `/tmp/hermes-both.err.log`

_Importance: 5 · Confidence: 1_
