---
type: CommandRun
title: Establish SSH Port Forwarding
description: Running SSH tunnel in background
resource: agentmemory://observation/obs_mxory3ws_5ee3bf8244c2
tags: ["SSH port forwarding", "Local port tunneling", "background process", "commandrun"]
timestamp: 2026-12-15T14:05:56.428832+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

An SSH tunnel was established in the background to forward traffic from local port 8099 to the remote host 10.1.2.1. Since it was run with background=true without notification settings, the process runs silently.

## Facts
- Command: ssh -o BatchMode=yes -o ExitOnForwardFailure=yes -N -L 8099:127.0.0.1:8099 root@10.1.2.1
- Process PID: 87166
- Session ID: proc_b73d867dd889
- Local port 8099 is being mapped to remote port 8099 on 10.1.2.1

## Concepts
- SSH port forwarding
- Local port tunneling
- background process

_Importance: 5 · Confidence: 1_
