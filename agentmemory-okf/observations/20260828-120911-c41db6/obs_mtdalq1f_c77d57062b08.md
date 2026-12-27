---
type: CommandRun
title: SSH connectivity test from Node.js child_process
description: Verified SSH connection to davec@192.168.88.128 with stripped Electron-like environment
resource: agentmemory://observation/obs_mtdalq1f_c77d57062b08
tags: ["Node.js child_process.spawn", "SSH connection testing", "SSH multiplexing ControlMaster ControlPersist", "Electron child process environment", "commandrun"]
timestamp: 2026-08-28T18:36:07.825184+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Node.js script tested SSH connectivity to 192.168.88.128 using child_process.spawn with a minimal environment mimicking an Electron-launched child. The connection succeeded, confirming SSH works from Node with the specified multiplexing and host-key settings, and the remote hostname is pro.local.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop
- Node.js spawned ssh with args: ControlPath=/tmp/hermes-test-pro.sock, ControlMaster=auto, ControlPersist=300, BatchMode=yes, StrictHostKeyChecking=accept-new, ConnectTimeout=10, identity /Users/davec/.ssh/id_rsa
- Environment stripped to only PATH, HOME, USER to simulate GUI-launched Electron child process
- SSH connection succeeded with exit code 0
- Stdout: NODE-SSH-OK and hostname pro.local
- Stderr: Warning: Permanently added 192.168.88.128 (ED25519) to known hosts

## Concepts
- Node.js child_process.spawn
- SSH connection testing
- SSH multiplexing ControlMaster ControlPersist
- Electron child process environment

## Files
- `/Users/davec/.ssh/id_rsa`
- `/tmp/hermes-test-pro.sock`
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
