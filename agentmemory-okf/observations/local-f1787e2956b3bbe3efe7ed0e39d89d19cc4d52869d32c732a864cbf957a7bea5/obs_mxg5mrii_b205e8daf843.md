---
type: CommandRun
title: TimeMachine status check timed out on two Macs
description: Inspected backup destinations and running status via SSH on pro.local and imacm1.local
resource: agentmemory://observation/obs_mxg5mrii_b205e8daf843
tags: ["TimeMachine backup status", "macOS Full Disk Access permission", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-12-09T13:19:06.186369+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A diagnostic command queried TimeMachine destination info, status, and latest backup on pro.local and imacm1.local over SSH. Both machines show idle backup state (Running=0), but pro.local cannot report the latest backup due to missing Full Disk Access permission for tmutil, and the command exceeded its 240s timeout.

## Facts
- pro.local has two network (SMB) TimeMachine destinations: TimeMachine2 (ID 19AB5578-E14D-4CC4-B4F5-81E053769AB3) and timemachine.
- imacm1.local has one network (SMB) TimeMachine destination: TimeMachine2 (ID 6A4C2877-A834-49C0-A831-5B200734BAA5).
- Both hosts report Running=0 and Percent=-1, indicating no backup currently in progress.
- pro.local tmutil latestbackup failed with a Full Disk Access permission error.
- imacm1.local tmutil latestbackup returned no output.
- The overall SSH command timed out after 240s (exit code 124).

## Concepts
- TimeMachine backup status
- macOS Full Disk Access permission
- SSH remote diagnostics

_Importance: 4 · Confidence: 1_
