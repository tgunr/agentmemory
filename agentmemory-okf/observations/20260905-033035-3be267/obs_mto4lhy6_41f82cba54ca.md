---
type: FileRead
title: Read local.py environment configuration
description: Inspecting subprocess environment sanitization logic
resource: agentmemory://observation/obs_mto4lhy6_41f82cba54ca
tags: ["environment sanitization", "subprocess isolation", "secret scrubbing", "Python interpreter isolation", "fileread"]
timestamp: 2026-09-05T08:33:27.578093+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 6
confidence: 1
---
# Summary

The user read a segment of the local environment configuration file. This reveals how Hermes handles security and isolation when spawning subprocesses for tools, specifically how it prevents environment pollution and credential leakage.

## Facts
- The file contains logic to sanitize environments for subprocesses to prevent secret leakage.
- PYTHONPATH and VIRTUAL_ENV are explicitly popped to prevent library conflicts (e.g., pydantic_core errors) between the Hermes venv and tool processes.
- Two tiers of sanitization exist: Tier 1 (always stripped) and Tier 2 (conditional based on inherit_credentials).
- Internal routing hints and Hermes-internal dynamic secrets (e.g., GATEWAY_RELAY_*) are strictly prohibited from child processes.

## Concepts
- environment sanitization
- subprocess isolation
- secret scrubbing
- Python interpreter isolation

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`

_Importance: 6 · Confidence: 1_
