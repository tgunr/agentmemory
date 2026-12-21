---
type: CommandRun
title: himalaya envelope list fails with unsupported --output flag
description: Terminal command returned exit code 2 due to invalid argument
resource: agentmemory://observation/obs_mwm6ve01_93f2f73b2cb0
tags: ["CLI command error", "himalaya email client", "commandrun"]
timestamp: 2026-11-18T14:00:42.911206+00:00
source: agentmemory
session_id: local-2dbd20e488e1f1ec5cba96760baedb13d5885c0c993742d8203231e1b981a668
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes with himalaya using JSON output formatting and pagination, but the command failed because himalaya's envelope list subcommand only accepts --account <NAME> and does not support --output or --page-size flags. The process exited with code 2.

## Facts
- Command: himalaya envelope list --account default --output json --page-size 60 'after 2026-11-16'
- Error: unexpected argument '--output' found
- Valid usage: himalaya envelope list --account <NAME>
- Exit code: 2

## Concepts
- CLI command error
- himalaya email client

_Importance: 3 · Confidence: 1_
