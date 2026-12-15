---
type: file_edit
title: Update hermes-cron documentation
description: Adding troubleshooting steps for script exit code 127
resource: agentmemory://observation/obs_mxnm1pth_acffd2bea139
tags: ["error 127 troubleshooting", "profile retirement", "cron job management", "hermes-cron", "file_edit"]
timestamp: 2026-12-14T18:33:00.917720+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 5
confidence: 1
---
# Summary

The documentation for hermes-cron was patched to include detailed troubleshooting for error code 127, which occurs when scripts reference retired profile paths. It also clarifies that model name changes in profiles do not necessarily imply a change in the script's underlying model invocation.

## Facts
- Exit code 127 with "No such file or directory" in hermes-cron indicates a script is attempting to exec into a retired profile path.
- Retired profiles are moved to ~/.hermes/_retired/<name>-<timestamp>/.
- Solution involves recovering scripts from the retired directory and moving them to ~/.hermes/scripts/ with their dependencies.
- Recommended fix includes grepping for dangling profile references in ~/.hermes/scripts and ~/.hermes/cron/jobs.json.

## Concepts
- error 127 troubleshooting
- profile retirement
- cron job management
- hermes-cron

## Files
- `hermes-cron`

_Importance: 5 · Confidence: 1_
