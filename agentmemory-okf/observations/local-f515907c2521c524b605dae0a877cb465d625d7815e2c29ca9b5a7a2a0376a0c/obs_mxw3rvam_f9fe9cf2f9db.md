---
type: CommandRun
title: opportunity_scanner config.yaml run succeeds but directory listing fails
description: Terminal command with exit code 2 due to missing output directory
resource: agentmemory://observation/obs_mxw3rvam_f9fe9cf2f9db
tags: ["Python venv and PyYAML version check", "opportunity_scanner CLI config validation", "shell command chaining and exit code propagation", "commandrun"]
timestamp: 2026-12-20T17:11:23.950978+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command verified the Python environment, ran opportunity_scanner against config.yaml successfully (exit=0, scanner reported valid config with 11 sources and 8 topics), but the final ls of the path stored in outdir.txt failed because that directory does not exist, resulting in an overall exit code 2 and is_error=true.

## Facts
- Command ran in /home/davec/.hermes/cache/scratch/js-verify with timeout 60s
- Four python3 installations found; active venv is Python 3.14.9 with PyYAML 6.0.3
- opportunity_scanner config.yaml printed OK: 11 sources (8 enabled), 8 topics, runs at 07:00 America/Chicago, output /home/davec/opportunities
- echo "exit=$?" showed exit=0 for the scanner portion
- outdir.txt contains /home/davec/.hermes/cache/scratch/js-verify/out-1797786663
- ls on that directory failed: "No such file or directory", causing overall exit_code 2
- task_id: 1d1e6b0e-189c-44e8-abfb-9ef02c38bf0a

## Concepts
- Python venv and PyYAML version check
- opportunity_scanner CLI config validation
- shell command chaining and exit code propagation

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/config.yaml`
- `/home/davec/.hermes/cache/scratch/js-verify/outdir.txt`
- `/home/davec/.hermes/cache/scratch/js-verify/out-1797786663`
- `/home/davec/opportunities`

_Importance: 5 · Confidence: 1_
