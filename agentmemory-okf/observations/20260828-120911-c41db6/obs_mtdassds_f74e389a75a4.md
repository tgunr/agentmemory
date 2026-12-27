---
type: CommandRun
title: SSH forward diagnostic script results
description: Ran /tmp/diag-fwd.sh to check SSH master+forward connections to pro and pve hosts
resource: agentmemory://observation/obs_mtdassds_f74e389a75a4
tags: ["SSH port forwarding", "SSH control sockets", "network diagnostics", "commandrun"]
timestamp: 2026-08-28T18:41:37.453633+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The diagnostic script checked SSH master connections with local port forwarding to two hosts. The pro host at 192.168.88.128 connected successfully and created a control socket. The pve host at 10.1.2.1 failed because local port 41239 was already in use, preventing the forward listener from being established and leaving no control socket.

## Facts
- Connection to pro (192.168.88.128) succeeded: exit=0, control socket /tmp/hermes-fwd-pro.sock exists
- Connection to pve (10.1.2.1) failed: port 127.0.0.1:41239 already in use, exit2=255, no control socket at /tmp/hermes-fwd-pve.sock
- Warning: Permanently added 192.168.88.128 (ED25519) to known hosts
- Overall script exit_code was 0

## Concepts
- SSH port forwarding
- SSH control sockets
- network diagnostics

## Files
- `/tmp/diag-fwd.sh`
- `/tmp/hermes-fwd-pro.sock`

_Importance: 5 · Confidence: 1_
