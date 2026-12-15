---
type: CommandRun
title: Check SSH server status and environment configuration
description: Diagnosing remote login availability and existing SSH environment variables
resource: agentmemory://observation/obs_mt5gg61z_f2c76913eeea
tags: ["SSH server status", "launchd", "environment variables", "remote login", "commandrun"]
timestamp: 2026-08-23T06:57:36.914221+00:00
source: agentmemory
session_id: 20260823_015520_096474
importance: 4
confidence: 1
---
# Summary

The command verifies the state of the SSH daemon and local network configuration. It confirms that SSH is active and identifies the host/user credentials stored in the Hermes environment configuration.

## Facts
- Remote Login is enabled on the system.
- Multiple com.openssh.sshd launchd jobs are running.
- Environment variables in ~/.hermes/.env are set: TERMINAL_SSH_HOST=192.168.88.7, TERMINAL_SSH_USER=davec.
- Local IP addresses are 10.1.2.7 and 192.168.88.7.

## Concepts
- SSH server status
- launchd
- environment variables
- remote login

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
