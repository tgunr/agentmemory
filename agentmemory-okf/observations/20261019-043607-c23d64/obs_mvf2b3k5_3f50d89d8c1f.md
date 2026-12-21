---
type: CommandRun
title: mini-suspend script refused due to hostname case mismatch
description: Ran ~/.hermes/scripts/mini-suspend.sh --dry-run on Mini.local
resource: agentmemory://observation/obs_mvf2b3k5_3f50d89d8c1f
tags: ["hostname case sensitivity", "shell script host validation", "commandrun"]
timestamp: 2026-10-19T09:38:52.220860+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 3
confidence: 1
---
# Summary

The terminal executed hostname and then attempted a dry-run of the mini-suspend script. The script aborted because the actual hostname "Mini.local" did not exactly match the expected "mini.local", indicating a case-sensitive host validation check. The process exited with code 0 even though an error message was emitted.

## Facts
- hostname returned "Mini.local"
- Script errored with: "mini-suspend only runs on mini.local (current host: Mini.local). Refusing."
- The rejection appears to be caused by case-sensitive hostname comparison (Mini.local vs mini.local)
- Command exit code was 0 despite the error being printed to stdout
- Output was piped through head -5, limiting visible lines

## Concepts
- hostname case sensitivity
- shell script host validation

## Files
- `~/.hermes/scripts/mini-suspend.sh`

_Importance: 3 · Confidence: 1_
