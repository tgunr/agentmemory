---
type: CommandRun
title: Check running SSH processes via ps aux
description: Terminal command: ps aux | grep sshd
resource: agentmemory://observation/obs_mufzuvjl_2794b34c5c3c
tags: ["SSH process monitoring", "ControlMaster/ControlPersist SSH multiplexing", "Hermes agent session snapshots", "macOS process listing", "commandrun"]
timestamp: 2026-09-24T20:38:19.949319+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

The agent ran ps aux | grep sshd to inspect active SSH daemon processes. Output shows multiple sshd sessions under both davec and root, including an active multiplexed SSH connection to 192.168.88.7 using ControlMaster/ControlPersist. The hermes agent infrastructure is wrapping shell commands in snapshot scripts under /tmp/hermes-snap-*.sh for session state management.

## Facts
- Command executed: ps aux | grep sshd, exit code 0
- Multiple sshd-session processes running for user davec and root on macOS
- Active SSH connection to davec@192.168.88.7 with ControlMaster=auto, ControlPersist=300, BatchMode=yes
- SSH ControlPath socket at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock
- Hermes agent snapshot mechanism wrapping commands at /tmp/hermes-snap-825237147919.sh
- PAM privilege separation visible: sshd [priv] (root) and sshd-session: davec@notty pairs

## Concepts
- SSH process monitoring
- ControlMaster/ControlPersist SSH multiplexing
- Hermes agent session snapshots
- macOS process listing

## Files
- `/tmp/hermes-snap-825237147919.sh`

_Importance: 4 · Confidence: 1_
