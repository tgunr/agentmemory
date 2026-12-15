---
type: Error
title: execute_code blocked by security policy
description: Attempted to run terminal command via Python subprocess
resource: agentmemory://observation/obs_mtsnh03m_e90ab5e8b90f
tags: ["security policy", "subprocess bypass", "shell-string approval", "Himalaya CLI", "error"]
timestamp: 2026-09-08T12:32:55.226171+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_073011
importance: 5
confidence: 1
---
# Summary

The agent attempted to use a Python script to execute a shell command via `hermes_tools.terminal`. This was blocked by a security guardrail designed to prevent bypassing shell-string approval checks through Python subprocesses.

## Facts
- The tool execution was blocked because execute_code allows arbitrary local Python and subprocess calls.
- Security policy requires using "normal tools" instead of wrapping terminal commands in Python scripts to avoid bypassing shell-string approval checks.
- The attempted command was intended to list Himalaya envelopes via CLI: `himalaya envelope list -a default -o json date 2026-09-08 order by date desc`

## Concepts
- security policy
- subprocess bypass
- shell-string approval
- Himalaya CLI

_Importance: 5 · Confidence: 1_
