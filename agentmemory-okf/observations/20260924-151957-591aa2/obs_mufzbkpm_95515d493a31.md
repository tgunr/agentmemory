---
type: CommandRun
title: List OpenWarp data directory contents
description: Inspected /Users/davec/.openwarp/data/
resource: agentmemory://observation/obs_mufzbkpm_95515d493a31
tags: ["OpenWarp data storage", "state store", "stream store", "commandrun"]
timestamp: 2026-09-24T20:23:19.447704+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

Ran ls -la on the OpenWarp data directory to inspect its structure. It contains two subdirectories: state_store.db and stream_store, both created on May 18. This confirms the data layout used by OpenWarp's storage layer.

## Facts
- Directory /Users/davec/.openwarp/data/ contains two entries: state_store.db and stream_store
- state_store.db is a directory with 9 entries (288 bytes), created May 18 14:11
- stream_store is a directory with 6 entries (192 bytes), created May 18 13:09
- Command exited with code 0 and no errors

## Concepts
- OpenWarp data storage
- state store
- stream store

## Files
- `/Users/davec/.openwarp/data/`

_Importance: 2 · Confidence: 1_
