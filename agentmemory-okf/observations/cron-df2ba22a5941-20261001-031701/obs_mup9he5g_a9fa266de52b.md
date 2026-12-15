---
type: Error
title: execute_code blocked by security policy
description: Attempted to run local Python script to query agentmemory API
resource: agentmemory://observation/obs_mup9he5g_a9fa266de52b
tags: ["security policy", "unattended session", "API probing", "agentmemory", "error"]
timestamp: 2026-10-01T08:17:42.623438+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20261001_031701
importance: 5
confidence: 1
---
# Summary

The user attempted to run a Python script to probe the local agentmemory API for specific concept sources. The security engine blocked the execution because arbitrary local Python code is restricted in this session mode to prevent unauthorized background processes.

## Facts
- Code attempted to read AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Code attempted to query http://127.0.0.1:3111/agentmemory/search for 'kilo' and 'hermes' sources
- Execution was blocked because execute_code allows arbitrary local Python which poses a risk in unattended/cron sessions

## Concepts
- security policy
- unattended session
- API probing
- agentmemory

## Files
- `.agentmemory/.env`

_Importance: 5 · Confidence: 1_
