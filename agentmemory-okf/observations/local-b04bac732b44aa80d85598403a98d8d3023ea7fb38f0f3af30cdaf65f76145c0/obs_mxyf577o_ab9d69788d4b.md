---
type: CommandRun
title: SSH service and key inventory check
description: Verified SSH daemon status, port 22 listeners, and ~/.ssh contents
resource: agentmemory://observation/obs_mxyf577o_ab9d69788d4b
tags: ["SSH service", "SSH keys", "systemd", "port 22", "commandrun"]
timestamp: 2026-12-22T08:05:14.052150+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to check SSH service status, confirm port 22 is listening, and list SSH public keys and directory contents. SSH is running and accessible on both IPv4 and IPv6. Multiple SSH keys are configured for GitHub, Bitbucket, Proxmox, MikroTik, and rsync backup purposes, indicating established remote access infrastructure.

## Facts
- SSH service is active (systemctl is-active ssh returned "active")
- SSH listening on port 22 for both IPv4 (0.0.0.0:22) and IPv6 ([::]:22)
- SSH public keys present: github_rsa.pub, id_rsa.pub, id_rsa.pve.root.pub, mikrotik_dsa.pub, pmn.pub, rsyncbackup.pub, tgunr-Bitbucket.pub, tgunr-GitHub.pub
- SSH directory (/home/davec/.ssh/) contains authorized_keys, config, known_hosts, and multiple private/public key pairs
- Command completed in 743ms with exit code 0 and no errors

## Concepts
- SSH service
- SSH keys
- systemd
- port 22

## Files
- `/home/davec/.ssh/`

_Importance: 5 · Confidence: 1_
