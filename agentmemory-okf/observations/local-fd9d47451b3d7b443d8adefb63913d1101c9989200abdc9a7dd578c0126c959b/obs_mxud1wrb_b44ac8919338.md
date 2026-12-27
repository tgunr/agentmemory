---
type: CommandRun
title: Listed agentmemory archive directories and sizes
description: Inspected /home/davec/data/agentmemory/_archive/ contents on 2026-12-19
resource: agentmemory://observation/obs_mxud1wrb_b44ac8919338
tags: ["disk usage inspection", "archive snapshot management", "SQLite state store", "stream store", "commandrun"]
timestamp: 2026-12-19T11:55:36.599332+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A terminal listing was run to inspect disk usage and contents of the agentmemory archive directory. This reveals that multiple dated snapshots exist, with one much larger snapshot (302M) that may warrant cleanup or retention review. The information helps assess archive size and storage layout.

## Facts
- Archive root /home/davec/data/agentmemory/_archive/ contains three subdirectories: opt-data-20261219 (302M), opt-data.migrated-20261219 (2.7M), and opt-data.old-20261219 (4.4M).
- Each archive snapshot contains state_store.db and a stream_store directory; opt-data-20261219 also has a data directory.
- The largest archive (302M) is opt-data-20261219, dated Dec 19 03:54, and contains stream_store modified Nov 23 09:18 plus state_store.db modified Dec 18 02:26.
- Command exited with code 0; no errors reported.

## Concepts
- disk usage inspection
- archive snapshot management
- SQLite state store
- stream store

## Files
- `/home/davec/data/agentmemory/_archive/`
- `/home/davec/data/agentmemory/_archive/opt-data-20261219/state_store.db`
- `/home/davec/data/agentmemory/_archive/opt-data-20261219/stream_store/`
- `/home/davec/data/agentmemory/_archive/opt-data.migrated-20261219/`
- `/home/davec/data/agentmemory/_archive/opt-data.old-20261219/`

_Importance: 3 · Confidence: 1_
