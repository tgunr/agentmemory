---
type: CommandRun
title: SSH discovery of Hermes systemd user services on pve.local
description: Ran remote command to locate hermes service files across multiple systemd paths
resource: agentmemory://observation/obs_mu1ivraa_fc2738925476
tags: ["systemd user services", "hermes-dashboard.service", "hermes-gateway.service", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-14T17:34:21.150968+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Executed an SSH command on pve.local to locate Hermes-related systemd service files in three directories. Two user-level systemd service files were discovered under davec's config directory, while no system-wide or .hermes directory services existed. This identifies where Hermes dashboard and gateway services are configured as user units.

## Facts
- SSH target host: pve.local
- Remote user: davec
- Found user service: /home/davec/.config/systemd/user/hermes-dashboard.service
- Found user service: /home/davec/.config/systemd/user/hermes-gateway.service
- No matches in /home/davec/.hermes/*.service (zsh glob error)
- No matches in /etc/systemd/system/*hermes*
- Command exit code: 0

## Concepts
- systemd user services
- hermes-dashboard.service
- hermes-gateway.service
- SSH remote command execution

## Files
- `/home/davec/.config/systemd/user/hermes-dashboard.service`
- `/home/davec/.config/systemd/user/hermes-gateway.service`

_Importance: 5 · Confidence: 1_
