---
type: discovery
title: System Directory and Project Structure Discovery
description: Exploring agentmemory and OKF project data directories
resource: agentmemory://observation/obs_mtaj4bva_d9aa6511b7e3
tags: ["data directory structure", "state storage", "backup archives", "SQLite database", "discovery"]
timestamp: 2026-08-26T20:11:14.324127+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 3
confidence: 1
---
# Summary

The agent performed a reconnaissance scan of the /Users/davec/data/ directory to identify the structure of agentmemory and various OKF-related projects. This provides visibility into data storage patterns, including SQLite databases, stream stores, and archived backups.

## Facts
- agentmemory directory contains state_store.db and stream_store
- kilo-okf contains a bundle directory
- hermes-okf contains multiple daily tar.gz backups and a bundle directory
- consolidated-okf contains a bundle directory, indexed.json, and nightly.log

## Concepts
- data directory structure
- state storage
- backup archives
- SQLite database

## Files
- `/Users/davec/data/agentmemory/data/state_store.db`
- `/Users/davec/data/agentmemory/data/stream_store`
- `/Users/davec/data/kilo-okf/bundle`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/consolidated-okf/indexed.json`

_Importance: 3 · Confidence: 1_
