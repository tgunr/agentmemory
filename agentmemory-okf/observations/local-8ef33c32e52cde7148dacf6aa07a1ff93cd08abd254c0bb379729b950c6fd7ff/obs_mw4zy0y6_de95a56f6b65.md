---
type: CommandRun
title: ifupdown2-pre service failed on pve.local
description: SSH diagnostic of network interface bring-up failure
resource: agentmemory://observation/obs_mw4zy0y6_de95a56f6b65
tags: ["systemd service failure", "ifupdown2 network interface bring-up", "ExecStartPre script error", "commandrun"]
timestamp: 2026-11-06T13:14:43.656486+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 6
confidence: 1
---
# Summary

An SSH command to pve.local diagnosed a failed ifupdown2-pre service. The systemd unit responsible for synchronizing boot-up network interface configuration failed because its ExecStartPre shell script exited with status 2 (INVALIDARGUMENT). The script attempts to set eno1 and eno4 interfaces up and wait for carrier on eno1. The networking service is currently inactive (dead), indicating the host's network interfaces were not brought up by ifupdown2.

## Facts
- Host: pve.local
- Service ifupdown2-pre.service is in failed state (Result: exit-code)
- Failed since Fri 2026-11-06 06:52:39 CST
- ExecStartPre script exited with code=exited, status=2 (INVALIDARGUMENT)
- Script attempts to bring up eno1 and eno4, then waits up to 110s for eno1 carrier
- networking service is inactive (dead)
- Service consumed 8ms CPU time, 1.7M memory peak

## Concepts
- systemd service failure
- ifupdown2 network interface bring-up
- ExecStartPre script error

## Files
- `/sys/class/net/eno1/carrier`
- `/sys/class/net/eno4/carrier`

_Importance: 6 · Confidence: 1_
