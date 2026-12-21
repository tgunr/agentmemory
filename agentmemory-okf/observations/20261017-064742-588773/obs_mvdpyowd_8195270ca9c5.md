---
type: Observation
title: Syncoid error catalog retrieved
description: Viewed sanoid-syncoid-operations skill from references/error-catalog.md
resource: agentmemory://observation/obs_mvdpyowd_8195270ca9c5
tags: ["ZFS replication", "syncoid error handling", "sanoid", "zfs send/receive", "observation"]
timestamp: 2026-10-18T11:05:31.782855+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Retrieved the sanoid/syncoid error catalog skill from references/error-catalog.md. The catalog documents real ZFS replication errors with meanings, fixes, and examples across five categories: dataset existence, snapshot mismatch, capacity, pipeline failures, and deprecation warnings. This provides operational guidance for troubleshooting syncoid replication jobs.

## Facts
- Skill name: sanoid-syncoid-operations
- Source file: references/error-catalog.md
- Catalog covers dataset existence errors, snapshot mismatch errors, capacity errors, pipeline errors, and deprecation warnings
- Common errors include "cannot open dataset does not exist" (source/target), "cowardly refusing to destroy existing target", "out of space", and mbuffer/pv pipeline failures
- Fixes include using syncoid --force, recreating parent datasets with zfs create, pruning snapshots, and checking earlier log entries for root causes

## Concepts
- ZFS replication
- syncoid error handling
- sanoid
- zfs send/receive

## Files
- `references/error-catalog.md`

_Importance: 4 · Confidence: 1_
