---
type: file_write
title: Write Server-CLI Triage Reference
description: Documenting patterns for diagnosing silent starts and unsafe process management
resource: agentmemory://observation/obs_msrdefcd_452e288987d9
tags: ["stdout buffering", "process management", "health probing", "Python interpreter environments", "SIGTERM behavior", "file_write"]
timestamp: 2026-08-13T10:23:30.316009+00:00
source: agentmemory
session_id: 20260813_045428_e116af
importance: 5
confidence: 1
---
# Summary

The agent documented three durable techniques for debugging long-lived server CLIs that appear to hang or behave unsafely. This provides a knowledge base for distinguishing between real service failures and reporting/process management artifacts.

## Facts
- Identified stdout buffering issues where banners vanish when output is piped or captured by agents.
- Recommended using PYTHONUNBUFFERED=1 or explicit flush=True to prevent silent hangs.
- Warned against substring-matching `ps` output for `--stop` commands to avoid killing unintended processes.
- Advised using the specific project interpreter rather than system `python3` to avoid syntax errors from stale environments.

## Concepts
- stdout buffering
- process management
- health probing
- Python interpreter environments
- SIGTERM behavior

## Files
- `/Users/davec/.hermes/skills/software-development/service-debugging/references/server-cli-silent-start-and-stop-safety.md`

_Importance: 5 · Confidence: 1_
