---
type: Search
title: Found prior agentmemory log rotation memory
description: Session search for agentmemory stdout log rotation returned a prior disk-usage fix
resource: agentmemory://observation/obs_mxmsp8m5_6da72f190b6e
tags: ["agentmemory log rotation", "copytruncate", "launchd LaunchAgent", "log disk usage", "memory search", "search"]
timestamp: 2026-12-14T04:51:29.885257+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 6
confidence: 1
---
# Summary

A session search for agentmemory log rotation surfaced a prior December 9 investigation of /tmp/agentmemory.log disk usage. The prior work recorded a copy-then-truncate rotator and LaunchAgent, but also found that process iii kept writing to the truncated /tmp file and that info-level logging could generate about 8MB per hour. This is relevant for diagnosing why logs continue filling the drive despite rotation.

## Facts
- Tool: session_search with query "agentmemory log rotation stdout log", limit 5, sort newest; mode discover, detail adaptive, success true.
- Found prior session local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8 titled "Resolve agentmemory log file disk usage" dated December 09, 2026 at 02:46 AM, model subquadratic/subq-savant-1.4, matched assistant message id 250600.
- Prior user messages asked to look in memory for problems with agentmemory and /tmp/agentmemory.log filling the hard drive, requesting the log be eliminated or controlled so it does not grow to huge proportions.
- Recorded memory: ~/.agentmemory/rotate-agentmemory-logs.sh uses copy-then-truncate rotation and archives /tmp/agentmemory.stdout.log and stderr logs to ~/.agentmemory/logs; LaunchAgent com.davec.agentmemory-logrotate runs every 15 minutes, triggers above >50MB, and keeps 7 gzipped files.
- Observed rotation issue: after rotating 2.1 MB and stderr, lsof showed process iii still writing to the same truncated /tmp file, which grew again immediately.
- Memory also notes iii-config.yaml has no logging.level, so info-level logging spams at about 8MB per hour.

## Concepts
- agentmemory log rotation
- copytruncate
- launchd LaunchAgent
- log disk usage
- memory search

## Files
- `/tmp/agentmemory.log`
- `~/.agentmemory/rotate-agentmemory-logs.sh`
- `~/.agentmemory/logs`
- `iii-config.yaml`

_Importance: 6 · Confidence: 1_
