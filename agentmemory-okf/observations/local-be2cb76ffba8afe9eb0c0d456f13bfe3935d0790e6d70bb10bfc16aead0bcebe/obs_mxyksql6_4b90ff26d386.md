---
type: CommandRun
title: Hermes kanban dispatcher stuck with zero workers
description: Diagnostic terminal command checked profile files and gateway logs for a stuck ready queue.
resource: agentmemory://observation/obs_mxyksql6_4b90ff26d386
tags: ["Hermes kanban dispatcher", "auth blocker", "worker spawning", "profile health", "CLI diagnostics", "commandrun"]
timestamp: 2026-12-22T10:43:30.330795+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 6
confidence: 1
---
# Summary

A terminal diagnostic inspected the Hermes default profile and gateway logs and found persistent dispatcher starvation: ready tasks were not spawning workers for over 51 consecutive ticks. The repeated blocker_auth warning points to an authentication or credential problem that needs profiling and queue inspection before workers can resume.

## Facts
- The default Hermes profile is at /home/davec/.hermes/profiles/default and contains config.yaml plus dated backups such as config.yaml.bak-20260827-061040, config.yaml.bak.agentmemory-fix, config.yaml.bak-naspath-20261031-103052, config.yaml.bak.optimize-20260830-105746, config.yaml.bak.tqfix.20260826_093323, and config.yaml.bak-tqrestore.
- Gateway log warnings show the kanban dispatcher stuck with a non-empty ready queue and 0 workers spawned, with the last tick held back by blocker_auth=***.
- Warnings repeat roughly every five minutes from 2026-12-22 04:01:11 through 04:42:02 UTC, with consecutive stuck ticks rising from 11 to 51.
- The logged remediation guidance is to check profile health including venv, PATH, and credentials, then run hermes kanban list --status ready.

## Concepts
- Hermes kanban dispatcher
- auth blocker
- worker spawning
- profile health
- CLI diagnostics

## Files
- `/home/davec/.hermes/profiles/default/config.yaml`
- `/home/davec/.hermes/logs/gateway.log`

_Importance: 6 · Confidence: 1_
