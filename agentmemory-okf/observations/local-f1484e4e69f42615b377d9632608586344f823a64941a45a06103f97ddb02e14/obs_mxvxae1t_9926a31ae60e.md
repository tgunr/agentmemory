---
type: CommandRun
title: Inspect AgentMemory observer plugin, config, and service health
description: Service is listening on port 3111; /health endpoint is not found
resource: agentmemory://observation/obs_mxvxae1t_9926a31ae60e
tags: ["AgentMemory", "plugin inspection", "service health endpoint", "commandrun"]
timestamp: 2026-12-20T14:09:50.751844+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The inspection confirmed the AgentMemory observer plugin exists with its main Python file and manifest, while the service itself is running locally through the iii process. The /health route is not available, so health checks should use a different endpoint or the service may expose status elsewhere.

## Facts
- ~/.hermes/plugins/agentmemory_observer contains __init__.py (7785 bytes) and plugin.yaml (170 bytes)
- No *.json files were found in the observer plugin directory
- ~/.hermes/config.yaml lines 915-945 include kilo-efficient provider settings and quick_commands such as action, am, apply, apply-show, audit-context, and classify
- Curl to http://10.1.2.1:3111/health returned {"error":{"code":"NOT_FOUND","message":"Not Found"}}
- Process iii with PID 15343 is listening on 127.0.0.1:3111

## Concepts
- AgentMemory
- plugin inspection
- service health endpoint

## Files
- `~/.hermes/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/plugins/agentmemory_observer/plugin.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
