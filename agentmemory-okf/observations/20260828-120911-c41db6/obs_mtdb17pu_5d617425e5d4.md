---
type: CommandRun
title: SSH control socket status check for desktop-ssh
description: Verified two SSH multiplexing sockets are alive
resource: agentmemory://observation/obs_mtdb17pu_5d617425e5d4
tags: ["SSH connection multiplexing", "SSH control sockets", "ssh -O check", "commandrun"]
timestamp: 2026-08-28T18:48:10.573802+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The terminal command inspected ~/.hermes/desktop-ssh/ and verified both SSH control sockets are alive. Socket eb36952b009b3866.sock connects to pro host 192.168.88.128 (pid 10214) and socket b7f3532a6f57432d.sock connects to pve host 10.1.2.1 (pid 10190), confirming active SSH master connections for connection multiplexing.

## Facts
- /Users/davec/.hermes/desktop-ssh/ contains two SSH control sockets
- eb36952b009b3866.sock → davec@192.168.88.128 (pro), Master running pid=10214
- b7f3532a6f57432d.sock → davec@10.1.2.1 (pve), Master running pid=10190
- Both SSH multiplexing connections are active via ssh -O check
- Command exited with code 0 and no errors

## Concepts
- SSH connection multiplexing
- SSH control sockets
- ssh -O check

## Files
- `/Users/davec/.hermes/desktop-ssh/eb36952b009b3866.sock`
- `/Users/davec/.hermes/desktop-ssh/b7f3532a6f57432d.sock`
- `/Users/davec/.hermes/desktop-ssh/`

_Importance: 4 · Confidence: 1_
