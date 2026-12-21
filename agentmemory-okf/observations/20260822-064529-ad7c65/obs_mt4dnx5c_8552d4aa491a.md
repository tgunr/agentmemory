---
type: CommandRun
title: Inspected running Hermes desktop and gateway processes
description: Process listing command returned one matching Hermes app process
resource: agentmemory://observation/obs_mt4dnx5c_8552d4aa491a
tags: ["process inspection", "macOS process listing", "Hermes desktop application", "commandrun"]
timestamp: 2026-08-22T12:51:53.612861+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

A terminal process check was run to identify active Hermes desktop, gateway, and slash-worker processes. The result showed the macOS Hermes desktop app running under PID 83855, while no separate gateway or worker processes were listed.

## Facts
- The command searched for the Hermes.app executable, gateway/run.py, and slash_worker processes using ps and grep, excluding grep itself and limiting output to 10 lines.
- Only one matching process was reported: PID 83855.
- The process started on Sat Aug 22 06:45:01 2026 and had elapsed runtime 01:06:52 at query time.
- The executable path was /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes.
- No gateway/run.py or slash_worker process appeared in the output.

## Concepts
- process inspection
- macOS process listing
- Hermes desktop application

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 2 · Confidence: 1_
