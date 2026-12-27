---
type: CommandRun
title: Polled for SSH processes to 192.168.88.128, found one to 192.168.88.7
description: Terminal command found PID 61956 on first attempt
resource: agentmemory://observation/obs_mtdakj9h_b9169c8d2d34
tags: ["SSH connection multiplexing (ControlMaster/ControlPersist)", "process polling and monitoring", "Hermes agent SSH infrastructure", "commandrun"]
timestamp: 2026-08-28T18:35:12.385937+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A terminal command polled for SSH processes targeting 192.168.88.128 and immediately found an active SSH connection (PID 61956) on the first attempt. The connection is actually to 192.168.88.7 as user davec, using Hermes SSH multiplexing with a ControlMaster socket and key-based authentication. The SSH session wraps the original polling command inside a bash -c with Hermes environment configuration, indicating this is part of the Hermes agent infrastructure.

## Facts
- Command polled up to 5 times every 0.5s for processes matching "ssh.*192.168.88.128"
- Found PID 61956 on attempt 1; process is ssh to davec@192.168.88.7 (not .128)
- SSH uses ControlPath=/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock, ControlMaster=auto, ControlPersist=300
- SSH options: BatchMode=yes, StrictHostKeyChecking=accept-new, ConnectTimeout=10, identity ~/.ssh/id_rsa
- The ssh session runs bash -c with Hermes environment setup and re-executes the original polling command
- Command completed with exit_code 0, no error

## Concepts
- SSH connection multiplexing (ControlMaster/ControlPersist)
- process polling and monitoring
- Hermes agent SSH infrastructure

## Files
- `/tmp/hermes-snap-fddd88035f85.sh`
- `~/.ssh/id_rsa`

_Importance: 5 · Confidence: 1_
