---
type: CommandRun
title: Probed agentmemory viewer and inspected state store paths
description: Local viewer responded with HTML; configured state stores exist under the data directory
resource: agentmemory://observation/obs_mrto33fi_6e9a0da73e99
tags: ["agentmemory", "viewer", "REST API", "state store", "stream store", "iii-config", "commandrun"]
timestamp: 2026-07-20T20:18:27.482383+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The command checked whether the local agentmemory viewer and REST API were responding, then verified the configured persistence locations. The viewer returned HTML, while the sessions endpoint did not show a response body in the sampled output. The configured file-based state and stream stores are present on disk.

## Facts
- curl to http://localhost:3113/ returned an HTML document, indicating the viewer is running.
- curl to http://localhost:3113/api/sessions produced no visible response body in the first 400 bytes.
- /Volumes/AI/agentmemory/iii-config.yaml configures iii-state as file_based with state_store.db at /Users/davec/data/agentmemory/data/state_store.db.
- The same config configures stream storage as file_based at /Users/davec/data/agentmemory/data/stream_store.
- Both configured state store paths exist under /Users/davec/data/agentmemory/data/.

## Concepts
- agentmemory
- viewer
- REST API
- state store
- stream store
- iii-config

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `/Users/davec/data/agentmemory/data/stream_store`

_Importance: 4 · Confidence: 1_
