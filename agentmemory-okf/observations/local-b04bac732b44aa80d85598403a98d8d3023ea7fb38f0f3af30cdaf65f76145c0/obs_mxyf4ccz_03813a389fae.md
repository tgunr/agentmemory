---
type: Error
title: Gateway restart command blocked from inside gateway process
description: Hermes gateway refused to execute restart-related command from within itself
resource: agentmemory://observation/obs_mxyf4ccz_03813a389fae
tags: ["Hermes gateway self-protection", "SIGTERM propagation", "gateway restart", "error"]
timestamp: 2026-12-22T08:04:34.067317+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command invoking hermes gateway restart was blocked by the gateway's self-protection mechanism. The gateway refuses to execute any restart, stop, or uninstall operation from within its own process because SIGTERM would propagate to child processes and terminate the command before completion. The user was instructed to run the restart command from a separate shell outside the running gateway instead.

## Facts
- Command attempted: hermes gateway restart --help plus grep for pause-for-update in hermes_cli and gateway Python files
- Error: command blocked because restarting/stopping/uninstalling gateway from inside gateway process would kill itself via SIGTERM propagation
- Task ID: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
- Tool call ID: call_2b9594cf22f8edfd18474d18
- Duration: 20 ms
- Paths searched: /home/davec/.hermes/hermes-agent/hermes_cli/*.py and /home/davec/.hermes/hermes-agent/gateway/*.py
- Recommended fix: run hermes gateway restart from a separate shell outside the running gateway

## Concepts
- Hermes gateway self-protection
- SIGTERM propagation
- gateway restart

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/*.py`
- `/home/davec/.hermes/hermes-agent/gateway/*.py`

_Importance: 5 · Confidence: 1_
