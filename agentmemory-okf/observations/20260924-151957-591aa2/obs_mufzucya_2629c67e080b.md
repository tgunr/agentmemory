---
type: CommandRun
title: Restart macOS OpenSSH sshd service via launchctl
description: Stopped and restarted com.openssh.sshd with sudo on macOS
resource: agentmemory://observation/obs_mufzucya_2629c67e080b
tags: ["launchctl", "OpenSSH", "sshd", "macOS service management", "SSH daemon restart", "commandrun"]
timestamp: 2026-09-24T20:37:55.852538+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 6
confidence: 1
---
# Summary

The OpenSSH SSH daemon (com.openssh.sshd) was restarted on macOS by stopping and starting its launchd service with sudo. The command completed successfully with no errors, meaning any pending sshd configuration changes are now active and a fresh daemon is accepting connections. Restarting sshd is typical after modifying sshd_config or to recover from connection issues.

## Facts
- Command: sudo launchctl stop com.openssh.sshd && sleep 1 && sudo launchctl start com.openssh.sshd
- Executed via the terminal tool as a post_tool_call hook
- Exit code was 0 with no stderr or output, indicating the restart succeeded
- Uses `sudo` to manage the system-level launchd job for OpenSSH
- A 1-second sleep separates the stop and start calls

## Concepts
- launchctl
- OpenSSH
- sshd
- macOS service management
- SSH daemon restart

_Importance: 6 · Confidence: 1_
