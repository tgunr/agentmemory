---
type: CommandRun
title: hermes config path reveals config location
description: Terminal command executed with restart warning
resource: agentmemory://observation/obs_mu9jg6su_cd00a45abe84
tags: ["Hermes CLI configuration", "hermes config path", "process restart", "commandrun"]
timestamp: 2026-09-20T08:12:23.784610+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 3
confidence: 1
---
# Summary

The terminal command `hermes config path` was executed, returning the Hermes configuration file located at /Users/davec/.hermes/config.yaml. The output included a warning that the serve process with pid 85032 requires a manual restart and may still be serving pre-update code. The command completed successfully with exit code 0.

## Facts
- Command executed: hermes config path
- Config file path: /Users/davec/.hermes/config.yaml
- Warning: serve [default] pid 85032 manual restart pending; may serve pre-update code
- Exit code: 0, no error

## Concepts
- Hermes CLI configuration
- hermes config path
- process restart

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
