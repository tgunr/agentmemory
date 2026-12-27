---
type: CommandRun
title: SSH inventory of Hermes state.db session counts
description: Ran on root@10.1.2.1 to list state.db files and count sessions in each SQLite database
resource: agentmemory://observation/obs_mxxyieoy_a7a4b60a2823
tags: ["SQLite database", "SSH remote execution", "Hermes state.db", "commandrun"]
timestamp: 2026-12-22T00:19:36.802915+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A remote SSH command inventoried state.db files under /home/davec on host 10.1.2.1, querying session counts from each SQLite database. The primary state.db is roughly 884MB, while profile, backup, snapshot, and retired WAL copies show session counts ranging from 0 to 180, indicating divergent state across Hermes database instances.

## Facts
- Command executed via SSH with 8s connect timeout and 60s overall timeout
- Main database /home/davec/.hermes/state.db is 884375552 bytes, dated Dec 21 18:09, owned by davec
- /home/davec/.hermes/profiles/default/state.db has 0 sessions
- /home/davec/.hermes/profiles/systems/state.db has 80 sessions
- /home/davec/.hermes/profiles/ctc/state.db has 3 sessions
- /home/davec/.hermes/profiles/free/state.db has 35 sessions
- /home/davec/.hermes.bak.20260727/state.db has 143 sessions
- /home/davec/.hermes/state-snapshots/20260616-162211-pre-update/state.db has 83 sessions
- Multiple retired-wal state.db copies all report 180 sessions
- Exit code 0, no error output

## Concepts
- SQLite database
- SSH remote execution
- Hermes state.db

## Files
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes.bak.20260727/state.db`
- `/home/davec/.hermes/profiles/default/state.db`
- `/home/davec/.hermes/profiles/systems/state.db`
- `/home/davec/.hermes/profiles/ctc/state.db`
- `/home/davec/.hermes/profiles/free/state.db`
- `/home/davec/.hermes/state-snapshots/20260616-162211-pre-update/state.db`
- `/home/davec/.hermes/state.db.retired-wal-*/state.db`

_Importance: 4 · Confidence: 1_
