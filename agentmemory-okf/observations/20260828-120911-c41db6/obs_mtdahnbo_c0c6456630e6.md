---
type: CommandRun
title: SSH connectivity test to Pro device at 192.168.88.128
description: Reproduced app's exact SSH parameters; both default and IPv4-forced connections succeeded
resource: agentmemory://observation/obs_mtdahnbo_c0c6456630e6
tags: ["SSH", "ControlMaster / ControlPersist connection multiplexing", "network connectivity verification", "commandrun"]
timestamp: 2026-08-28T18:32:57.681040+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to reproduce the app's exact SSH connection to the Pro device IP 192.168.88.128. Both the default connection and an IPv4-forced (-4) connection succeeded, returning APP-SSH-OK and APP-SSH4-OK respectively, confirming the host is reachable and identifies as pro.local.

## Facts
- SSH to davec@192.168.88.128 succeeded with exit=0; hostname returned: pro.local
- SSH with -4 (force IPv4) also succeeded with exit4=0
- Connection used ControlMaster=auto, ControlPersist=300, BatchMode=yes, StrictHostKeyChecking=accept-new, ConnectTimeout=10, socket at $HOME/.hermes/desktop-ssh/test_pro.sock
- ED25519 host key for 192.168.88.128 was added to known hosts

## Concepts
- SSH
- ControlMaster / ControlPersist connection multiplexing
- network connectivity verification

_Importance: 4 · Confidence: 1_
