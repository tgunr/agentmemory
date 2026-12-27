---
type: CommandRun
title: Failed attempt to list turboquant provider models due to empty $VENV variable
description: post_tool_call hook, terminal tool, cwd=/Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt9y10w8_ad11df6580b1
tags: ["environment variable expansion", "shell command execution", "Python CLI", "model provider listing", "hermes_cli.model_switch", "commandrun"]
timestamp: 2026-08-26T10:20:48.196479+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A terminal command failed because the $VENV environment variable was empty, causing bash to attempt executing an empty command instead of the Python interpreter. The command intended to query the turboquant provider's available models through hermes_cli.model_switch.list_provider_models and display their IDs, names, and context lengths. Despite the error, the exit code was 0.

## Facts
- Command attempted to run Python code via "$VENV -c" to list turboquant provider models using hermes_cli.model_switch.list_provider_models
- Error: bash: line 4: : command not found - caused by empty or unset $VENV environment variable
- Exit code was 0 despite the error message being printed
- Python code would have printed model count and details (id, name, context_length) for each turboquant model
- Command was piped through head -30 to limit output

## Concepts
- environment variable expansion
- shell command execution
- Python CLI
- model provider listing
- hermes_cli.model_switch

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 4 · Confidence: 1_
