---
type: CommandRun
title: Investigated agentmemory capability denials in Hermes logs
description: Searched ~/.hermes/profiles/develop/logs for agentmemory references
resource: agentmemory://observation/obs_mxvxh3od_27caedac511c
tags: ["plugin capability checking", "agentmemory_observer", "tools.override permission denial", "Hermes CLI logs", "commandrun"]
timestamp: 2026-12-20T14:15:03.900456+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet to list recent Hermes profile logs and grep for "agentmemory". The logs reveal that the agentmemory_observer plugin repeatedly attempted to use the tools.override capability and was consistently denied because the capability was not granted. This indicates a permission/entitlement gap blocking agentmemory observer tooling.

## Facts
- Logs directory: /Users/davec/.hermes/profiles/develop/logs/ containing agent.log, gateway.log, errors.log, mcp-stderr.log
- Four log files contain "agentmemory": agent.log, errors.log, gateway.log, mcp-stderr.log
- Repeated capability_check entries show plugin=agentmemory_observer requesting capability=tools.override
- Every check returned decision=deny with evidence=not granted, checked_by=plugin_capability_granted
- Denials occurred repeatedly between 08:13:54 and 08:14:55 on 2026-12-20

## Concepts
- plugin capability checking
- agentmemory_observer
- tools.override permission denial
- Hermes CLI logs

## Files
- `/Users/davec/.hermes/profiles/develop/logs/agent.log`
- `/Users/davec/.hermes/profiles/develop/logs/gateway.log`
- `/Users/davec/.hermes/profiles/develop/logs/errors.log`
- `/Users/davec/.hermes/profiles/develop/logs/mcp-stderr.log`

_Importance: 5 · Confidence: 1_
