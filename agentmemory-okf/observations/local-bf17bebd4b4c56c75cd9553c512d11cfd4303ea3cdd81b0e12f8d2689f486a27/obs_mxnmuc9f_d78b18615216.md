---
type: file_edit
title: Update hermes-cron documentation
description: Patching documentation for blocked_config errors
resource: agentmemory://observation/obs_mxnmuc9f_d78b18615216
tags: ["pre-flight gate", "cron job skills", "credential management", "hermes-cron", "file_edit"]
timestamp: 2026-12-14T18:55:16.371941+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The documentation for hermes-cron was patched to include a detailed explanation of the 'blocked_config' error. This error occurs when a job's required skill cannot be initialized due to missing credentials or environment prerequisites, preventing the job from even starting.

## Facts
- Added detailed documentation for the [blocked_config] error state.
- Error explanation: Pre-flight gate triggered when an attached skill is missing prerequisites (credentials, env vars, commands).
- Provides troubleshooting steps: check jobs.json, detach skill via `hermes cron edit --clear-skills`, or add skill after setup.
- Clarifies difference between task failure and pre-flight blockage.

## Concepts
- pre-flight gate
- cron job skills
- credential management
- hermes-cron

## Files
- `hermes-cron`

_Importance: 5 · Confidence: 1_
