---
type: CommandRun
title: Inspect Hermes cron jobs via SSH
description: Checking scheduled tasks on pve.local
resource: agentmemory://observation/obs_mu9og8qf_c3c4b3c7df0a
tags: ["SSH remote execution", "YAML syntax error", "cron scheduling", "configuration management", "commandrun"]
timestamp: 2026-09-20T10:32:24.372622+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

Ran a remote command via SSH to list Hermes cron jobs and inspect help documentation. The execution revealed a critical YAML syntax error in the remote config file preventing new configuration changes from being applied.

## Facts
- The Hermes configuration file on the remote host is corrupted.
- Error location: /home/davec/.hermes/config.yaml at line 936.
- Error detail: "mapping values are not allowed in this context" (YAML syntax error).
- Hermes is currently running on the last known good configuration.
- No scheduled jobs are currently active due to the configuration error.

## Concepts
- SSH remote execution
- YAML syntax error
- cron scheduling
- configuration management

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
