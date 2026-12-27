---
type: file_write
title: Write v2 fix script for ifupdown2-pre carrier gate
description: Replaces broken v1 systemd drop-in with a real script to avoid shell escaping issues
resource: agentmemory://observation/obs_mw4zyq8t_ee20f12b6a7e
tags: ["systemd drop-in", "ifupdown2", "network carrier readiness", "ExecStartPre", "shell escaping", "file_write"]
timestamp: 2026-11-06T13:15:16.443135+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 8
confidence: 1
---
# Summary

A v2 fix script was written to replace a broken v1 systemd drop-in for ifupdown2-pre. The v1 failed due to shell escaping problems causing syntax errors that held back networking. The v2 approach moves logic into a standalone script that brings physical links up and waits for carrier, always exiting 0 as a readiness hint rather than a hard gate.

## Facts
- Written /tmp/fix-carrier-gate-v2.sh (1518 bytes)
- v1 drop-in failed: systemd re-processed backslashes, sh saw stray ")" and exited 2 (status=2/INVALIDARGUMENT), holding back networking.service -> eno1 down, no default route
- Script creates /usr/local/bin/wait-nic-carrier.sh which brings eno1 and eno4 up, waits up to 110s for carrier on eno1, always exits 0
- Creates systemd drop-in /etc/systemd/system/ifupdown2-pre.service.d/zzz-wait-nic-carrier.conf with ExecStartPre and TimeoutStartSec=180
- Runs daemon-reload, dry run, resets failed units, starts ifupdown2-pre and networking, checks eno1 address and default route

## Concepts
- systemd drop-in
- ifupdown2
- network carrier readiness
- ExecStartPre
- shell escaping

## Files
- `/tmp/fix-carrier-gate-v2.sh`

_Importance: 8 · Confidence: 1_
