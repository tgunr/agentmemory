---
type: Error
title: Command blocked by security scan
description: Curl command failed due to security policy
resource: agentmemory://observation/obs_muttwbfw_16cee6ca61eb
tags: ["security scan", "schemeless URL", "command injection prevention", "cron job security", "error"]
timestamp: 2026-10-04T13:00:15.976896+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261004_080010
importance: 5
confidence: 1
---
# Summary

The terminal command execution was blocked by a security scan because it used a schemeless URL in a context that could be interpreted as a cron job. This prevents potential remote code execution or unauthorized downloads during automated tasks.

## Facts
- Command attempted to use curl with wttr.in/?format=3
- Command attempted to list himalaya envelopes
- Security error: [MEDIUM] Schemeless URL in sink context
- Error suggests setting approvals.cron_mode: approve in config.yaml to allow such commands

## Concepts
- security scan
- schemeless URL
- command injection prevention
- cron job security

_Importance: 5 · Confidence: 1_
