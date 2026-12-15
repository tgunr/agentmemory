---
type: Error
title: Command execution blocked by security scan
description: Terminal command failed due to security policy violation
resource: agentmemory://observation/obs_mu96bsps_41f7bebabfc7
tags: ["security scan", "schemeless URL", "command injection prevention", "security policy", "error"]
timestamp: 2026-09-20T02:05:03.900440+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260919_210030
importance: 5
confidence: 1
---
# Summary

The attempt to fetch weather data via curl was intercepted by a security mechanism because the URL lacked an explicit scheme (http/https). This prevents potential command injection or unsafe downloads in automated/cron environments.

## Facts
- Command attempted to use curl with a schemeless URL (wttr.in)
- Security scan flagged "Schemeless URL in sink context" as a MEDIUM risk
- The error suggests setting approvals.cron_mode: approve in config.yaml to allow such commands in cron contexts

## Concepts
- security scan
- schemeless URL
- command injection prevention
- security policy

_Importance: 5 · Confidence: 1_
