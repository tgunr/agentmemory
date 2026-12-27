---
type: Observation
title: Staged memory updates for himalaya dates and Time Machine
description: Memory proposal b056a78f was staged for approval and is not yet applied.
resource: agentmemory://observation/obs_mxkrt1z2_caaa242277b1
tags: ["memory staging", "himalaya IMAP envelope list", "day-exclusive date filtering", "logrotate", "Time Machine backup targets", "pending approval workflow", "observation"]
timestamp: 2026-12-12T18:50:55.934415+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A memory tool call staged a batch that removes an agentmemory log-size check, corrects himalaya date-filter semantics, and adds Time Machine backup target paths. The proposal is pending approval as b056a78f and was not automatically applied. It must be reviewed with /memory pending and approved or discarded.

## Facts
- memory tool call returned success true with staged true and proposal_staged true; pending_id is b056a78f.
- Review command is /memory pending; approve applies the batch, discard drops it; background review may not delete memory entries unattended.
- Removed old memory text: "Check agentmemory log size tomorrow to verify growth rate with warn level and logrotate."
- Patched himalaya note: envelope list --account default date <yyyy-mm-dd> is exact-day; after is day-exclusive, so use after 2026-08-28 for Aug 29; IMAP sometimes returns 0 rows with warnings and should be retried; marker is ~/.hermes/email-triage-lastrun.txt (UTC).
- Added Time Machine mapping on pve: [TimeMachine] to /tmpool/timemachine (Mini); [TimeMachine2] to /tank/backup (pro + iMacM1); tmpool is the small pool.

## Concepts
- memory staging
- himalaya IMAP envelope list
- day-exclusive date filtering
- logrotate
- Time Machine backup targets
- pending approval workflow

## Files
- `~/.hermes/email-triage-lastrun.txt`
- `/tmpool/timemachine`
- `/tank/backup`

_Importance: 5 · Confidence: 1_
