---
type: file_edit
title: Add argument substitution to exec quick command handler
description: run_inbound.py patch substitutes $1/$@ placeholders before executing quick commands
resource: agentmemory://observation/obs_mu6x6pgm_333b6a0e7e79
tags: ["quick command argument substitution", "exec quick command", "hermes_cli.quick_command_args", "file_edit"]
timestamp: 2026-09-18T12:13:37.506504+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

Modified run_inbound.py so exec-type quick commands substitute user-provided arguments ($1 / $@ placeholders) before execution, ensuring prompts reach the script instead of expanding to empty in the shell. Previously commands ran without argument substitution.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/gateway/run_inbound.py in the exec quick command branch
- Added import of substitute_quick_command_args from hermes_cli.quick_command_args
- Added exec_cmd = substitute_quick_command_args(exec_cmd, event.get_command_args().strip()) before running the command
- Patch applied successfully; lint status ok

## Concepts
- quick command argument substitution
- exec quick command
- hermes_cli.quick_command_args

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 4 · Confidence: 1_
