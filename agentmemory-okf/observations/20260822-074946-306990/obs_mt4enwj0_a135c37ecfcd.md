---
type: FileRead
title: Read basic-memory config.json
description: /Users/davec/.basic-memory/config.json
resource: agentmemory://observation/obs_mt4enwj0_a135c37ecfcd
tags: ["application configuration", "JSON config file", "semantic search embedding", "basic-memory app settings", "fileread"]
timestamp: 2026-08-22T13:19:52.425169+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 2
confidence: 1
---
# Summary

Read the basic-memory application configuration file. It defines two local projects, dev environment, sqlite database, enabled semantic search via fastembed, and cloud/auth settings with no API key configured yet.

## Facts
- File contains 82 lines, 2700 bytes, valid JSON, not truncated
- Environment is "dev", default project is "main"
- Two projects configured: "main" at /Users/davec/basic-memory and "gcode-debugger" at /Volumes/Work/Buildbotics/gcode-debugger, both in local mode
- Database backend is sqlite; semantic search enabled with fastembed provider, model bge-small-en-v1.5, batch size 64
- Semantic search settings: vector_k=100, min_similarity=0.55, sync_batch_size=64
- Cloud settings present: cloud_client_id, cloud_domain (authkit.app), cloud_host (cloud.basicmemory.com); cloud_api_key is null
- Auto-update enabled, last checked 2026-08-15T10:54:30.845335

## Concepts
- application configuration
- JSON config file
- semantic search embedding
- basic-memory app settings

## Files
- `/Users/davec/.basic-memory/config.json`

_Importance: 2 · Confidence: 1_
