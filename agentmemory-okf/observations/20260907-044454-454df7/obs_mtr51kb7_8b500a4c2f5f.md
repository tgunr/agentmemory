---
type: CommandRun
title: Remote systemd unit check for hermes, docmost, and node
description: SSH command to inspect systemd unit metadata on 10.1.2.1 as davec
resource: agentmemory://observation/obs_mtr51kb7_8b500a4c2f5f
tags: ["systemd units", "systemctl cat", "systemd user units", "SSH remote command", "commandrun"]
timestamp: 2026-09-07T11:09:15.654269+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command checked systemd unit metadata for hermes, docmost, and node on 10.1.2.1. No matching unit metadata lines were returned for those service names, while the davec user systemd directory is present. This may mean the services are not defined as expected systemd units or their metadata lacks those fields, since stderr was hidden.

## Facts
- SSH command to davec@10.1.2.1 completed with exit_code 0 and no error.
- For services hermes, docmost, and node, systemctl cat piped through grep returned no lines matching User, ExecStart, WorkingDirectory, or Description; stderr was suppressed with 2>/dev/null.
- The remote user systemd directory exists at /home/davec/.config/systemd/user, with listing drwxr-xr-x 6 davec davec 13 Aug 28 04:08.

## Concepts
- systemd units
- systemctl cat
- systemd user units
- SSH remote command

## Files
- `/home/davec/.config/systemd/user`

_Importance: 3 · Confidence: 1_
