---
type: Error
title: Memory update rejected for exceeding character limit
description: Attempted memory batch would reach 4,161/4,096 chars; no changes applied
resource: agentmemory://observation/obs_mxkrsyqq_c0c7543bfff5
tags: ["memory tool", "memory quota", "all-or-nothing batch", "agentmemory", "Time Machine storage mapping", "error"]
timestamp: 2026-12-12T18:50:51.746361+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

A memory update tried to remove a stale agentmemory log-size note and add Time Machine storage mappings, but the combined edits exceeded the memory quota by 65 characters. The tool rejected the entire batch, leaving memory unchanged at 4,075/4,096 chars. Retry should include additional removals or shortened patches.

## Facts
- memory tool call target was "memory" with a 2-operation batch; current usage is 4,075/4,096 chars.
- The batch would bring memory to 4,161/4,096 chars, so at least 65 more chars must be freed.
- Operation 1 removes: "Check agentmemory log size tomorrow to verify growth rate with warn level and logrotate."
- Operation 2 adds: "Time Machine on pve: share [TimeMachine] → /tmpool/timemachine serves Mini; [TimeMachine2] → /tank/backup (dataset tank/backup) serves pro + iMacM1. tmpool is the small pool."
- The batch is all-or-nothing; no operations were applied.
- Tool advised adding removals or shortening patches of other stale entries to the same batch, then retrying.

## Concepts
- memory tool
- memory quota
- all-or-nothing batch
- agentmemory
- Time Machine storage mapping

_Importance: 3 · Confidence: 1_
