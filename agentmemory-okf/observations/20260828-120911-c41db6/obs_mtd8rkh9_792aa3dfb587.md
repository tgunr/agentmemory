---
type: CommandRun
title: Search for placeholder strings in Hermes app.asar
description: Verified absence of TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, GW-MOUNT-HERE in running asar
resource: agentmemory://observation/obs_mtd8rkh9_792aa3dfb587
tags: ["asar archive inspection", "string search in binary archive", "app.asar", "commandrun"]
timestamp: 2026-08-28T17:44:41.322753+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Searched for three specific marker strings in the running Hermes desktop asar archive using grep. All three strings returned zero matches, indicating they are not present in the currently deployed asar. The asar was last modified on Aug 28 at 12:43:24 2026.

## Facts
- TEST-SWITCHER-BUTTON count: 0 in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- NESTED-PLACEHOLDER count: 0 in the same asar file
- GW-MOUNT-HERE count: 0 in the same asar file
- asar file mtime: Aug 28 12:43:24 2026, size: 8824431 bytes

## Concepts
- asar archive inspection
- string search in binary archive
- app.asar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
