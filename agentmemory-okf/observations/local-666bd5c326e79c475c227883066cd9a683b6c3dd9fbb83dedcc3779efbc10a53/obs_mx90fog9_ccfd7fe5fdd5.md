---
type: CommandRun
title: SSH command lists systemd user services and finds apple-music-add-all.service
description: Remote execution on root@10.1.2.1 via SSH with 120s timeout
resource: agentmemory://observation/obs_mx90fog9_ccfd7fe5fdd5
tags: ["systemd user services", "servicios de systemd de usuario", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-04T13:19:14.313548+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

An SSH command was run against a remote host to inspect user-level systemd services and locate any service files referencing apple-music-add-all or server.js. The command succeeded, revealing multiple existing services and confirming that apple-music-add-all.service exists and matches the search pattern. This matters because it identifies the location of an existing systemd service unit relevant to the apple-music-add-all integration.

## Facts
- Command: ssh -o ConnectTimeout=10 root@10.1.2.1 'ls /home/davec/.config/systemd/user/; echo ---; grep -rl "apple-music-add-all\|server.js" /home/davec/.config/systemd/user/ 2>/dev/null'
- Exit code 0, status ok, no error; duration 52940 ms
- Directory listing includes: apple-music-add-all.service, ddupdate.service/timer, design-journal.service/timer, hermes-dashboard.service, hermes-gateway.service, openclaw-gateway.service, openclaw-gateway.service.bak, sh.brew.atuin-server.service, synergy.service, and others
- grep matched /home/davec/.config/systemd/user/apple-music-add-all.service for pattern "apple-music-add-all|server.js"

## Concepts
- systemd user services
- servicios de systemd de usuario
- SSH remote command execution

## Files
- `/home/davec/.config/systemd/user/apple-music-add-all.service`

_Importance: 4 · Confidence: 1_
