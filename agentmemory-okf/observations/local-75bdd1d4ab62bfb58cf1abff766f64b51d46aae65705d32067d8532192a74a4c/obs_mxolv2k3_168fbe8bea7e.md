---
type: CommandRun
title: Inspect GitKraken logs and performance
description: Debugging Git push failure and application startup performance
resource: agentmemory://observation/obs_mxolv2k3_168fbe8bea7e
tags: ["git push error", "branch protection", "performance profiling", "pre-push hook", "commandrun"]
timestamp: 2026-12-15T11:15:37.011133+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 4
confidence: 1
---
# Summary

The user attempted to inspect GitKraken's error logs and performance metrics. The output reveals a failed git push because the remote server refuses to allow the deletion of the current 'main' branch, alongside detailed application startup timings.

## Facts
- A git push to 'github.com:tgunr/hermes-agent.git' failed with error: '[remote rejected] main (refusing to delete the current branch: refs/heads/main)'
- GitKraken startup timings: Splash screen (277ms), Initial render (2655ms), Repo Tab loaded (4267ms)
- A pre-push hook ran in 1.37 seconds with no matching push files for lint/typecheck

## Concepts
- git push error
- branch protection
- performance profiling
- pre-push hook

## Files
- `~/.gitkraken/error-log.txt`
- `~/.gitkraken/perf-timings.json`
- `~/.gitkraken/logs/`

_Importance: 4 · Confidence: 1_
