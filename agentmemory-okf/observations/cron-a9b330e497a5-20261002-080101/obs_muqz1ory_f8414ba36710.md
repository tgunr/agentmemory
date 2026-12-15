---
type: Error
title: Terminal command blocked by security scan
description: curl request to wttr.in failed due to security policy
resource: agentmemory://observation/obs_muqz1ory_f8414ba36710
tags: ["security policy", "schemeless URL", "command injection prevention", "error"]
timestamp: 2026-10-02T13:01:06.091906+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261002_080101
importance: 3
confidence: 1
---
# Summary

The attempt to fetch weather information via curl was blocked by a security policy because the URLs lacked explicit schemes (e.g., https://). This prevents potential command injection or redirection attacks via schemeless URLs.

## Facts
- Command attempted to use curl with schemeless URLs (wttr.in)
- Security scan identified [MEDIUM] risk: Schemeless URL in sink context
- Exit code: -1

## Concepts
- security policy
- schemeless URL
- command injection prevention

_Importance: 3 · Confidence: 1_
