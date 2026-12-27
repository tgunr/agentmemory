---
type: CommandRun
title: Repeated kilo-usage-chip TypeError in Hermes desktop log
description: grep of ~/.hermes/logs/desktop.log for kilo-usage-chip errors
resource: agentmemory://observation/obs_mu9n0aep_2e437215fd27
tags: ["error boundary", "TypeError undefined property access", "renderer crash", "kilo-usage-chip", "Hermes desktop log", "commandrun"]
timestamp: 2026-09-20T09:52:00.426705+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the Hermes desktop log for kilo-usage-chip related errors. The output shows five recurring TypeError instances where the kilo-usage-chip component attempts to read a 'key' property from undefined, each followed by a renderer crash. This indicates a repeated runtime failure in the contrib:kilo-usage chip UI component.

## Facts
- Component error-boundary:contrib:kilo-usage:kilo-usage-chip throws TypeError: Cannot read properties of undefined (reading 'key')
- Errors appear in pairs: renderer console error followed by renderer crash:main, at 07:46:34, 07:48:04, 08:03:04, 09:33:22, 09:34:20 UTC
- Total desktop.log lines: 63337; log path: /Users/davec/.hermes/logs/desktop.log
- Grep output saved to /tmp/kilo_full_err.txt via terminal command

## Concepts
- error boundary
- TypeError undefined property access
- renderer crash
- kilo-usage-chip
- Hermes desktop log

## Files
- `/Users/davec/.hermes/logs/desktop.log`
- `/tmp/kilo_full_err.txt`

_Importance: 5 · Confidence: 1_
