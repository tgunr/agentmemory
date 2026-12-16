---
type: FileRead
title: Read gateway/run.py configuration logic
description: Examining environment bridging and config loading implementation
resource: agentmemory://observation/obs_mtbetmce_9d43c5108579
tags: ["environment variable bridging", "configuration hierarchy", "managed scope overlay", "environment variable expansion", "fileread"]
timestamp: 2026-08-27T10:58:42.395644+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of the configuration bridging logic in the gateway's entry point. This reveals how the system handles the hierarchy between `.env` files, `config.yaml`, and administrator-managed overlays to set environment variables.

## Facts
- The script bridges `config.yaml` values into environment variables using a specific mapping for terminal settings (e.g., `TERMINAL_ENV`, `TERMINAL_TIMEOUT`).
- It uses `managed_scope.apply_managed_overlay` to ensure administrator-pinned values override user configurations.
- The configuration loading process involves expanding environment variables (`_expand_env_vars`) before bridging.
- `HERMES_TURN_LEASE_TIMEOUT` is initialized from `DEFAULT_CONFIG` to prevent ambient process/dotenv values from compromising lease safety.

## Concepts
- environment variable bridging
- configuration hierarchy
- managed scope overlay
- environment variable expansion

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
