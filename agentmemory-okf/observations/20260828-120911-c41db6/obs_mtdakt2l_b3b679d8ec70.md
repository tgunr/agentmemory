---
type: CommandRun
title: SSH connectivity verification to Pro device
description: Terminal command checking identity key, stale control sockets, and reproducing app Pro SSH
resource: agentmemory://observation/obs_mtdakt2l_b3b679d8ec70
tags: ["SSH ControlMaster/ControlPersist connection multiplexing", "SSH identity key authentication", "hermes-ssh control sockets", "commandrun"]
timestamp: 2026-08-28T18:35:25.098738+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Verified SSH connectivity to a Pro device at 192.168.88.128. The identity key exists, a stale control socket from a prior session was found in the hermes-ssh temp directory, and a fresh SSH connection using the same options as the app succeeded, confirming the Pro device is reachable and responsive.

## Facts
- Identity key exists at /Users/davec/.ssh/id_rsa (1679 bytes, Nov 11 2024)
- Stale hermes-ssh control socket exists: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock
- SSH to davec@192.168.88.128 succeeded with ControlPath, ControlMaster=auto, ControlPersist=300, BatchMode=yes, StrictHostKeyChecking=accept-new, ConnectTimeout=10
- Remote command output: PRO-SSH-OK, hostname pro.local, exit code 0
- Host key 192.168.88.128 (ED25519) was added to known hosts

## Concepts
- SSH ControlMaster/ControlPersist connection multiplexing
- SSH identity key authentication
- hermes-ssh control sockets

## Files
- `/Users/davec/.ssh/id_rsa`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock`

_Importance: 5 · Confidence: 1_
