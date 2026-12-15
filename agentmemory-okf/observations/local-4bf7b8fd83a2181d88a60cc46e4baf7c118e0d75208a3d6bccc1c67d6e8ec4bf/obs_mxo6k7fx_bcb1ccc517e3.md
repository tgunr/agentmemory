---
type: Error
title: execute_code blocked by security policy
description: Attempted execution of local Python script in cron job
resource: agentmemory://observation/obs_mxo6k7fx_bcb1ccc517e3
tags: ["security policy", "cron job restriction", "subprocess bypass", "unattended session security", "error"]
timestamp: 2026-12-15T04:07:15.885536+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 7
confidence: 1
---
# Summary

An automated cron task attempted to run a Python script using `execute_code` to inspect configuration files and directory structures. The request was blocked by the security layer to prevent unapproved subprocess execution in unattended sessions.

## Facts
- The tool call `execute_code` was blocked due to security restrictions regarding arbitrary local Python and subprocess calls.
- The system prevents cron jobs from using `execute_code` because they run without user presence to approve potentially unsafe actions.
- The blocked code attempted to list files in `~/.config/himalaya/` and `~/.hermes/cron` via `hermes_tools.terminal`.

## Concepts
- security policy
- cron job restriction
- subprocess bypass
- unattended session security

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/cron`

_Importance: 7 · Confidence: 1_
