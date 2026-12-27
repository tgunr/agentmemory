---
type: discovery
title: Retired Hermes WAL directories found on pve.local
description: SSH inspection of /home/davec/.hermes/state.db.retired-wal-*
resource: agentmemory://observation/obs_mu1k5rpv_ea07bceeb93f
tags: ["SQLite WAL", "retired WAL", "Hermes state database", "database recovery", "WAL checkpoint", "state.db", "discovery"]
timestamp: 2026-09-14T18:10:07.880120+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local listed retired Hermes WAL directories and printed their manifest.json. Two retired snapshots were found, each containing a full copy of state.db (~128 MB) with its WAL and SHM files. The manifest indicates the captured WAL frames were committed by a retired generation and applying them to the current main database is an operator decision requiring inspection first.

## Facts
- Two retired WAL directories exist: state.db.retired-wal-20260914-180642-935005 and state.db.retired-wal-20260914-180654-920037
- Each directory contains manifest.json (1358 bytes), state.db (134672384 bytes), state.db-shm (32768 bytes), state.db-wal (37112 bytes)
- Active .hermes directory also has state.db-shm and state.db-wal present
- manifest.json captured_at: 2026-09-13T06:22:46Z; database path /home/davec/.hermes/state.db
- main file: page_count 32879, page_size 4096, change_counter 2060, application_id 681198451, valid true, user_version 0
- main sha256: 638723a5b92de791af8d299664eefeb746b21397fdaa2e67e0ade0250a6a48b8; identity [82, 137476]; mode copied
- path_generation_at_capture.-wal identity: [82, 188497]; pid 3523916; python 3.11.15
- shm sha256: a1c78e17da80f865dd0aed53256af6e163d739100591798c736411cf0b49a225
- Manifest note: WAL frames were committed by the retired generation; operator must decide whether they belong on the current main file
- Suggested inspection: hermes sessions recover --inspect-only

## Concepts
- SQLite WAL
- retired WAL
- Hermes state database
- database recovery
- WAL checkpoint
- state.db

## Files
- `/home/davec/.hermes/state.db.retired-wal-20260914-180642-935005`
- `/home/davec/.hermes/state.db.retired-wal-20260914-180654-920037`
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
