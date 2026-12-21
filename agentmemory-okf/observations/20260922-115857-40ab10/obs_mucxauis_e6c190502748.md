---
type: FileRead
title: Read multi-profile gateways documentation
description: Hermes agent docs on running many gateways at once
resource: agentmemory://observation/obs_mucxauis_e6c190502748
tags: ["multi-profile gateways", "Hermes agent profiles", "multiplexing gateway", "service supervisor (launchd/systemd/s6/Docker)", "gateway lifecycle management", "fileread"]
timestamp: 2026-09-22T17:03:27.745608+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

Read the Hermes documentation page explaining how to run multiple gateway/profiles simultaneously on one machine. It contrasts the default one-process-per-profile supervised service model with a single multiplexing gateway alternative, and details lifecycle commands, exit codes, and supervisor behavior for launchd, systemd, s6, and Docker.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/website/docs/user-guide/multi-profile-gateways.md
- Sidebar position: 4; title: Running Many Gateways at Once
- Covers operating multiple profiles as managed services on a single machine
- One-process-per-profile model uses per-profile LaunchAgent, systemd user/system service, Windows Scheduled Task, or s6/Docker service
- Alternative: single multiplexing gateway serving every profile from one process
- Multiplexing verbs: hermes -p <name> gateway run (attaches, exit 0), hermes gateway start/restart --all, hermes gateway run --replace, --force
- Service supervisor attach exits 75 (not 0) so systemd/s6/launchd restart and retry the unit
- Quick start commands: hermes profile create, profile setup, gateway install, gateway start per profile

## Concepts
- multi-profile gateways
- Hermes agent profiles
- multiplexing gateway
- service supervisor (launchd/systemd/s6/Docker)
- gateway lifecycle management

## Files
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/multi-profile-gateways.md`

_Importance: 3 · Confidence: 1_
