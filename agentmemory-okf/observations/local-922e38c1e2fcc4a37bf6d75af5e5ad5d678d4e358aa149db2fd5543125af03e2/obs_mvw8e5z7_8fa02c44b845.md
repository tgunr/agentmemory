---
type: discovery
title: Hermes Configuration and Process Inspection
description: Investigating .hermes directory contents and running hermes processes
resource: agentmemory://observation/obs_mvw8e5z7_8fa02c44b845
tags: ["configuration management", "process monitoring", "hermes-agent recovery", "python environment management", "discovery"]
timestamp: 2026-10-31T10:01:18.014875+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

The user inspected the Hermes configuration files and active processes. Found a significant amount of configuration backups and an active hermes-agent process performing a specialized closure repair/update task.

## Facts
- Primary config file located at /Users/davec/.hermes/config.yaml
- Multiple backup files exist in .hermes, including .bak-tqrestore and timestamped backups
- A long-running python process (PID 11939) is executing a hermes-agent recovery/closure repair script
- The running process is using a hermes-managed python version: /Users/davec/.hermes/tools/python-3.14.9...

## Concepts
- configuration management
- process monitoring
- hermes-agent recovery
- python environment management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
