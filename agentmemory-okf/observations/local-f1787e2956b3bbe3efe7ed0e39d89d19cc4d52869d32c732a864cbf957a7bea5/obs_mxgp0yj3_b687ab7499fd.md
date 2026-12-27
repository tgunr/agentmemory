---
type: CommandRun
title: Verify and delete redundant Time Machine sparsebundles after copy check
description: Remote SSH cleanup on 10.1.2.1 of /tmpool/timemachine/pro.sparsebundle and iMacM1.sparsebundle
resource: agentmemory://observation/obs_mxgp0yj3_b687ab7499fd
tags: ["Time Machine sparsebundle backups", "zfs pool capacity check", "SSH remote command execution", "smart approval auto-approval", "commandrun"]
timestamp: 2026-12-09T22:22:01.167392+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 6
confidence: 1
---
# Summary

After verifying destination sparsebundle copies matched source sizes exactly, redundant pro and iMacM1 bundles were removed from /tmpool/timemachine to free space on the tmpool pool, leaving only the Mini.sparsebundle. The pool remains at 77% capacity with 852G free.

## Facts
- Byte counts matched exactly for both bundles: pro 571772083892 bytes source vs destination, iMacM1 445301393745 bytes source vs destination
- Deleted /tmpool/timemachine/pro.sparsebundle and /tmpool/timemachine/iMacM1.sparsebundle; only /tmpool/timemachine/Mini.sparsebundle remained
- tmpool pool: alloc 2.79T, free 852G, cap 77%; zfs tmpool used 2.03T, avail 535G; Mini.sparsebundle size 1.5T
- Command was flagged (delete in root path) and auto-approved by smart approval; total duration ~46801 ms

## Concepts
- Time Machine sparsebundle backups
- zfs pool capacity check
- SSH remote command execution
- smart approval auto-approval

## Files
- `/tmpool/timemachine/pro.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tmpool/timemachine/Mini.sparsebundle`

_Importance: 6 · Confidence: 1_
