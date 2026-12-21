---
type: Search
title: OKF mirror script reference found in cron jobs.json
description: Searched /Users/davec/.hermes/cron/jobs.json for agentmemory-kilo-hooks pattern
resource: agentmemory://observation/obs_mt5ktwfr_22ccc32c66cc
tags: ["AgentMemory", "cron jobs", "launchctl", "REST service", "OKF mirror", "search"]
timestamp: 2026-08-23T09:00:16.114890+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A file search located a cron job entry in jobs.json that runs the OKF mirror script via bash. The entry documents expected stdout values and notes that EXPORT_FAILED or BRIDGE_FAILED suggests the AgentMemory REST service on :3111 is down, requiring a launchctl reload of com.github.agentmemory.plist.

## Facts
- Search pattern: agentmemory-kilo-hooks|Servers/agentmemory
- Match found at line 47 of /Users/davec/.hermes/cron/jobs.json
- Referenced script: /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh
- Expected script outputs: COMMITTED_AND_PUSHED, COMMITTED_LOCAL_ONLY, NO_CHANGES, PARENT_POINTER_BUMPED, EXPORT_FAILED, BRIDGE_FAILED
- EXPORT_FAILED or BRIDGE_FAILED indicates AgentMemory REST service on :3111 is likely down
- Service restart method: launchctl unload/load ~/Library/LaunchAgents/com.github.agentmemory.plist

## Concepts
- AgentMemory
- cron jobs
- launchctl
- REST service
- OKF mirror

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
