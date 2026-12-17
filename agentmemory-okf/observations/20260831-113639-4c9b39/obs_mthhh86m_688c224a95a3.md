---
type: CommandRun
title: List contents of downloaded zip archive
description: Inspecting files within 0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip
resource: agentmemory://observation/obs_mthhh86m_688c224a95a3
tags: ["JSON export", "zip archive inspection", "data export", "commandrun"]
timestamp: 2026-08-31T16:59:40.075130+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 3
confidence: 1
---
# Summary

The user ran an unzip command to list the contents of a downloaded zip file while filtering out asset-server entries. This provides a preview of the JSON export data available in the archive, including authentication, billing, and backend configuration files.

## Facts
- Archive contains 105 files totaling approximately 67 MB
- Key files identified: prod-mc-auth-mgmt-api.json, prod-mc-billing.json, and prod-grok-backend.json
- File structure follows a TTL/export pattern: ttl/30d/export_data/[UUID]/

## Concepts
- JSON export
- zip archive inspection
- data export

## Files
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`

_Importance: 3 · Confidence: 1_
