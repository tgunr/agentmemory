---
type: Error
title: Terminal command blocked by security scan
description: Attempted to fetch weather data via curl
resource: agentmemory://observation/obs_mupjkxlg_8a7adf37746f
tags: ["security scan", "schemeless URL", "command injection prevention", "error"]
timestamp: 2026-10-01T13:00:23.948639+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261001_080016
importance: 3
confidence: 1
---
# Summary

The attempt to use curl to fetch weather information was blocked by a security middleware. The scanner flagged the use of a URL without an explicit scheme (http/https) as a medium security risk.

## Facts
- Command: curl -s --max-time 15 "wttr.in/?format=%l:+%c+%t+(feels+%f),+%w+wind,+%h+humidity"
- Error: BLOCKED: Security scan — [MEDIUM] Schemeless URL in sink context
- Security policy prohibits commands that download content via schemeless URLs in certain contexts

## Concepts
- security scan
- schemeless URL
- command injection prevention

_Importance: 3 · Confidence: 1_
