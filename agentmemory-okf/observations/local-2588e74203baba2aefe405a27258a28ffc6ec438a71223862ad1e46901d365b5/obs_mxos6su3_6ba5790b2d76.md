---
type: Error
title: Terminal command blocked by security policy
description: SSH command attempt to copy system config failed
resource: agentmemory://observation/obs_mxos6su3_6ba5790b2d76
tags: ["security policy enforcement", "SSH remote command execution", "Apache configuration management", "single-query mode constraints", "error"]
timestamp: 2026-12-15T14:12:41.979808+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

An attempt to backup and inspect an Apache SSL configuration file via SSH was blocked by the security engine. The system prevents dangerous operations like copying system configuration files when running in automated single-query mode without human-in-the-loop approval.

## Facts
- Command: ssh root@10.1.2.1 'cp -a /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf /tmp/...'
- Reason: Command flagged as dangerous due to copying files into system config paths
- Constraint: Single-query mode (-q) prevents execution of dangerous commands without explicit user approval

## Concepts
- security policy enforcement
- SSH remote command execution
- Apache configuration management
- single-query mode constraints

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 5 · Confidence: 1_
