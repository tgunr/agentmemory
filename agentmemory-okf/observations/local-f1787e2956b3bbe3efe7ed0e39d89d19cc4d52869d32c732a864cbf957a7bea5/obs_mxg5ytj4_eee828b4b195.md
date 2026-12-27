---
type: decision
title: Time Machine migration plan: re-run copy after Macs stop backing up
description: Partial rsync killed mid-copy; user chose to retry after stopping backups
resource: agentmemory://observation/obs_mxg5ytj4_eee828b4b195
tags: ["Time Machine migration", "rsync interruption", "bundle copy", "decision"]
timestamp: 2026-12-09T13:28:28.672379+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 7
confidence: 1
---
# Summary

The Time Machine bundle migration from tmpool to tank was interrupted mid-rsync because both Macs began writing new backups into the bundles while the copy was in progress. The user chose to re-run the copy to completion after stopping the Macs from backing up, then delete the originals on tmpool.

## Facts
- Copies on tank were killed partway: pro bundle 254/710 bands, iMacM1 bundle 977/1660 bands
- Both Macs started writing new backups into bundles on tmpool while rsync was running, causing the kill
- Nothing has been deleted yet
- Macs are currently pointed at TimeMachine2, which holds the partial bundles
- User decided: re-run the copy to completion (Macs must stop backing up first), then delete the tmpool originals

## Concepts
- Time Machine migration
- rsync interruption
- bundle copy

_Importance: 7 · Confidence: 1_
