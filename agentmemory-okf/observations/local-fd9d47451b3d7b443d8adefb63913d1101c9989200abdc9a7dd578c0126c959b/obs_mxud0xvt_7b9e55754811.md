---
type: CommandRun
title: Inspect agentmemory directory and state_store.db size
description: Shell check of /home/davec/data/agentmemory contents and compose config paths
resource: agentmemory://observation/obs_mxud0xvt_7b9e55754811
tags: ["agentmemory data directory layout", "state_store.db size inspection", "Docker compose state directory (compose-state)", "engine-config.yaml", "commandrun"]
timestamp: 2026-12-19T11:54:51.401811+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A terminal inspection was run to map the agentmemory data directory and check the size of its state database. The directory layout and the 208M state_store.db were confirmed, but the config grep for a file_path key returned no results, so that detail remains unresolved.

## Facts
- /home/davec/data/agentmemory/ contains: agentmemory.nohup, _archive/, compose/, compose-state/, observability/, state_store.db (10764 bytes as dir entry), stream_store/
- state_store.db actual disk usage is 208M (du -shx)
- grep for 'file_path' in compose-state/*/agentmemory-3111/engine-config.yaml produced no matching lines (output not shown)
- Command exited 0 with no errors; only listing/du output was returned

## Concepts
- agentmemory data directory layout
- state_store.db size inspection
- Docker compose state directory (compose-state)
- engine-config.yaml

## Files
- `/home/davec/data/agentmemory/`
- `/home/davec/data/agentmemory/state_store.db`
- `/home/davec/data/agentmemory/compose-state`

_Importance: 2 · Confidence: 1_
