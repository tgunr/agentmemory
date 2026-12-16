---
type: Error
title: Command execution blocked by security policy
description: Attempted to read script via python heredoc
resource: agentmemory://observation/obs_mvwgz66f_b26b1e415e21
tags: ["security policy", "command execution blocking", "heredoc", "error"]
timestamp: 2026-10-31T14:01:34.979210+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 5
confidence: 1
---
# Summary

An attempt to inspect a shell script via a python heredoc was flagged as a dangerous command pattern and blocked. The agent needs to find a non-heredoc method to read the file or adjust the security configuration if this is part of a scheduled task.

## Facts
- The command attempted to read /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh using a python heredoc
- The execution was blocked by the system's security engine
- Error message suggests setting approvals.cron_mode: approve in config.yaml to allow dangerous commands in cron contexts

## Concepts
- security policy
- command execution blocking
- heredoc

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 5 · Confidence: 1_
