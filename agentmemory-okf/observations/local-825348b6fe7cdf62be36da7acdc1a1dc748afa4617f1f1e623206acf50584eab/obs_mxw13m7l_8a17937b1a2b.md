---
type: CommandRun
title: freefall CLI run fails with unrecognized --mode argument
description: Terminal command executed in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw13m7l_8a17937b1a2b
tags: ["CLI argument parsing", "freefall CLI", "commandrun"]
timestamp: 2026-12-20T15:56:33.201719+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to run the freefall CLI with a --mode dry-run flag, but the CLI does not recognize this argument. The program printed its usage and an error about unrecognized arguments, though the shell exit code was 0. This indicates the --mode option is not supported by the current version of freefall.cli run.

## Facts
- Command: cd /Users/davec/Work/freefall && PYTHONPATH= timeout 120 .venv/bin/python -m freefall.cli run --provider kilo:kilo-auto/efficient --decider local --text "open a new tab in Safari" --mode dry-run 2&>1 | tail -40
- Error: freefall: error: unrecognized arguments: --mode dry-run
- Exit code: 0 (shell exit code from tail)
- Provider specified: kilo:kilo-auto/efficient
- Decider: local
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab

## Concepts
- CLI argument parsing
- freefall CLI

## Files
- `/Users/davec/Work/freefall`

_Importance: 4 · Confidence: 1_
