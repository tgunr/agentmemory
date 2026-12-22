---
type: CommandRun
title: Hermes update check and plan executed
description: Terminal command ran hermes update --check and --plan
resource: agentmemory://observation/obs_mxyeycp0_2d2d63e851a0
tags: ["hermes update", "service restart", "systemd", "auto-approval", "commandrun"]
timestamp: 2026-12-22T07:59:54.564272+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

The hermes update check confirmed the system is on stable v1.0.8. The update plan proposes installing git and restarting the gateway service under systemd. Because the command restarts services and kills agents, it was flagged but auto-approved under a previously saved 'always' rule.

## Facts
- hermes is up to date with stable v1.0.8 (a6a705983d77)
- Update plan: install git v1.0.8 @ a6a70598
- Profiles affected: default, ctc, free, systems
- Gateway service (pid 493143, systemd @ a6a70598) requires restart via drain-first SIGUSR1 when supported
- Command was flagged (restarts gateway, kills running agents) and auto-approved by a saved 'always' approval
- Exit code 0, no error, duration 4670 ms

## Concepts
- hermes update
- service restart
- systemd
- auto-approval

_Importance: 5 · Confidence: 1_
