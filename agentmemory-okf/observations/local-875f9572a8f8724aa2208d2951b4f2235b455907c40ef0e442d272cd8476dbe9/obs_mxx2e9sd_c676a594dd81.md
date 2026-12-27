---
type: CommandRun
title: Verified AM worker processes and port 3111 listener
description: Post-tool output from terminal command checking service status
resource: agentmemory://observation/obs_mxx2e9sd_c676a594dd81
tags: ["process monitoring", "port listening check", "pgrep", "lsof", "commandrun"]
timestamp: 2026-12-21T09:20:36.109584+00:00
source: agentmemory
session_id: local-875f9572a8f8724aa2208d2951b4f2235b455907c40ef0e442d272cd8476dbe9
importance: 3
confidence: 1
---
# Summary

A terminal command checked whether the AM worker (dist/index.mjs) was running and whether port 3111 was accepting connections. Both checks succeeded: worker processes were found and port 3111 is listening, confirming the service is operational.

## Facts
- pgrep found processes matching dist/index.mjs: PID 1856863 (bash), PID 2060665 (sh), PID 2060666 (MainThread)
- lsof shows TCP port 3111 is LISTENing by process http PID 2060549 user davec on IPv4
- Command exit code was 0, status ok, duration 457ms
- Task ID: cron:df2ba22a5941:fc0d7dbf2d3f4a84aa5c8410138b152d

## Concepts
- process monitoring
- port listening check
- pgrep
- lsof

## Files
- `dist/index.mjs`

_Importance: 3 · Confidence: 1_
