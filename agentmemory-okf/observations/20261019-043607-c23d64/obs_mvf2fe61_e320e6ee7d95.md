---
type: FileRead
title: Read run_inbound.py implementation
description: Inspecting gateway command dispatch logic
resource: agentmemory://observation/obs_mvf2fe61_e320e6ee7d95
tags: ["command dispatch", "shell execution", "command redaction", "subshell environment", "quick commands", "fileread"]
timestamp: 2026-10-19T09:42:12.598444+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 6
confidence: 1
---
# Summary

The user read a portion of the gateway's inbound command processing logic. This section details how 'quick commands' (shell execution and aliases) are dispatched and secured before reaching the main command registry.

## Facts
- The gateway handles "quick commands" (type: exec or alias) that bypass the agent loop and do not require LLM calls.
- Quick commands of type 'exec' run shell commands using asyncio.create_subprocess_shell within the gateway process.
- Subprocess environments are built using build_subprocess_env() from tools.environments.local.
- Sensitive output from quick commands is redacted using agent.redact.redact_sensitive_text.
- Quick commands undergo access checks via _check_slash_access to prevent unauthorized execution.

## Concepts
- command dispatch
- shell execution
- command redaction
- subshell environment
- quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 6 · Confidence: 1_
