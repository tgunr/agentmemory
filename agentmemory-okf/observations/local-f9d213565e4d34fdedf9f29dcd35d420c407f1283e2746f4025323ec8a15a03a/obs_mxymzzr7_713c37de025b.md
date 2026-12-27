---
type: CommandRun
title: hermes config set YOUTUBE_API_KEY verified
description: execute_code via hermes_tools terminal
resource: agentmemory://observation/obs_mxymzzr7_713c37de025b
tags: ["environment variable configuration", "hermes CLI config", ".env file management", "secret redaction", "commandrun"]
timestamp: 2026-12-22T11:45:08.035686+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A code execution verified that `hermes config set YOUTUBE_API_KEY` writes the key to a .env file inside the configured HERMES_HOME directory. The command completed successfully with exit code 0, and the secret value was redacted in the captured output before the scratch directory was cleaned up.

## Facts
- execute_code ran a bash snippet via hermes_tools.terminal with timeout=120
- Command set HERMES_HOME to a temp dir and ran `hermes config set YOUTUBE_API_KEY test_value_123`
- Output confirmed: "✓ Set YOUTUBE_API_KEY in /home/davec/.hermes/cache/scratch/vtest.BVL0gO/.env"
- .env file content shown with value redacted: YOUTUBE_API_KEY=***
- exit_code 0, status ok/success, error_message null, is_error false
- Kernel: mode session, reused true, execution_count 67, duration_seconds 10.17
- Temp directory removed with rm -rf after verification

## Concepts
- environment variable configuration
- hermes CLI config
- .env file management
- secret redaction

## Files
- `/home/davec/.hermes/cache/scratch/vtest.BVL0gO/.env`

_Importance: 5 · Confidence: 1_
