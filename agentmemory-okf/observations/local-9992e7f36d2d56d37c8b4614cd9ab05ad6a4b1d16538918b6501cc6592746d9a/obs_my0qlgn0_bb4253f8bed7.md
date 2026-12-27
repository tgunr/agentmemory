---
type: CommandRun
title: Inspect Hermes config and directory for location/weather settings
description: Ran terminal command; no error
resource: agentmemory://observation/obs_my0qlgn0_bb4253f8bed7
tags: ["config inspection", "timezone", "cron", "commandrun"]
timestamp: 2026-12-23T23:01:20.892183+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 2
confidence: 1
---
# Summary

The command checked for Google-related files, relevant location/weather configuration keys, and Hermes profile layout. It found only an empty timezone setting and no other matching location or weather keys.

## Facts
- No matching ~/.hermes/*google* or ~/.hermes/google* paths were listed
- ~/.hermes/config.yaml contains `timezone: ''` at line 1174
- The config grep for location, weather, city, timezone, or calendar returned only the timezone line
- ~/.hermes/profiles contains ctc, default, free, and systems

## Concepts
- config inspection
- timezone
- cron

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
