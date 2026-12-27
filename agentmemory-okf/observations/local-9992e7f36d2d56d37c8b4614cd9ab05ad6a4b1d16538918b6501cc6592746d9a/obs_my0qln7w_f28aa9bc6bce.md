---
type: Error
title: execute_code blocked in unattended cron session
description: Security policy prevents arbitrary Python during cron runs
resource: agentmemory://observation/obs_my0qln7w_f28aa9bc6bce
tags: ["cron security", "execute_code blocking", "shell approval bypass", "error"]
timestamp: 2026-12-23T23:01:29.420254+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 2
confidence: 1
---
# Summary

An unattended cron job attempted to run arbitrary Python via execute_code to grep config and cron files for location/weather hints. The call was blocked by security policy because cron sessions have no user to approve subprocess execution. The agent should use normal approved tools or enable cron_mode approval for trusted profiles.

## Facts
- Tool: execute_code invoked with Python calling hermes_tools.terminal
- Status: error/blocked; duration 2787ms
- Task ID: cron:579965e2d62f:ebf8d065154f49a69d42ea084a1ad63d
- Intended grep for weather/forecast/home city/address/zip/Texas cities in ~/.hermes config files
- Intended search for wind-down/evening cron entries under ~/.hermes
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks; no user present in cron
- Remediation: use normal tools instead, or set approvals.cron_mode if profile intentionally trusted

## Concepts
- cron security
- execute_code blocking
- shell approval bypass

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
