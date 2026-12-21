---
type: CommandRun
title: iii service ports and config discovered
description: Terminal grep of iii-config.yaml plus lsof listening ports
resource: agentmemory://observation/obs_mrtobm9l_bb492a020004
tags: ["port configuration", "service discovery", "iii REST API", "listening ports", "commandrun"]
timestamp: 2026-07-20T20:25:05.141174+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A terminal command grepped iii-config.yaml for port-related settings and listed listening TCP ports filtered for node/iii/LISTEN. It confirmed port 3111 in the config and found the iii process listening on ports 49134, 3111, and 3112, indicating the REST API and streams services are running.

## Facts
- iii-config.yaml contains port: 3111
- allowed_origins: [\"http://localhost:3111\", \"http://localhost:3113\", \"http://127.0.0.1:3111\", \"http://127.0.0.1:3113\"]
- iii process listening on *:49134
- iii process listening on 127.0.0.1:3111
- iii process listening on 127.0.0.1:3112
- Config file path: /Volumes/AI/agentmemory/iii-config.yaml

## Concepts
- port configuration
- service discovery
- iii REST API
- listening ports

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
