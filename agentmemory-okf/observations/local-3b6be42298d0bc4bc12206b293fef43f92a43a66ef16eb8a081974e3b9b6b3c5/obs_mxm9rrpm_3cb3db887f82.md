---
type: CommandRun
title: Terminal command inspects hermes processes and services
description: hostname, launchctl list, and ps on local machine
resource: agentmemory://observation/obs_mxm9rrpm_3cb3db887f82
tags: ["hermes CLI", "launchd services", "process inspection", "hermes runtime", "commandrun"]
timestamp: 2026-12-13T20:01:35.242099+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command was run to inspect the local machine's hostname, running hermes-related launchd services, and the process tree around PID 27429. The output confirms multiple hermes services are active, including a hermes_cli gateway process spawned via osascript. This matters for understanding the running hermes runtime environment on the local system.

## Facts
- Hostname is Mini.local
- Active hermes launchd services: ai.hermes.webui-watchdog, ai.hermes.webui (PID 92276), com.davec.hermes.gitautocommit (PID 92251), com.nousresearch.hermes.runtime.2c2014054b76, com.nousresearch.hermes.runtime.71c6f83b9374 (PID 27426), ai.hermes.basic-memory-obsidian-backfill (PID 92284)
- PID 27429 runs /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3 -m hermes_cli.main --profile default gateway run --quiet, started Sun Dec 13 13:47:33 2026
- PID 27429's parent is PID 27426, an osascript -l JavaScript launcher
- Command completed successfully (status ok, duration 296 ms, no error)

## Concepts
- hermes CLI
- launchd services
- process inspection
- hermes runtime

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
