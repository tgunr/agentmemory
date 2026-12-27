---
type: CommandRun
title: Inspected Hermes process environment variables
description: queried /proc/493143/environ for hermes/systemd/INVOC settings
resource: agentmemory://observation/obs_mxyf27in_41caefbdc0e2
tags: ["systemd", "process environment variables", "Hermes gateway", "cgroup memory pressure", "/proc/[pid]/environ", "commandrun"]
timestamp: 2026-12-22T08:02:54.479002+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command extracted null-delimited environment variables from process 493143 and filtered for hermes, systemd, and INVOC entries. The output confirms the process is a Hermes gateway running as a systemd-supervised child under user slice user@501, with Hermes home at /home/davec/.hermes and memory pressure monitoring configured via cgroup. This establishes the runtime context and supervision model for the Hermes agent process.

## Facts
- PID 493143 has HERMES_HOME=/home/davec/.hermes and HERMES_SUPERVISED_CHILD=1
- INVOCATION_ID=326cf3f8d1da4b81bb6ca26c49694243
- MEMORY_PRESSURE_WATCH points to hermes-gateway.service cgroup under user@501.service
- SYSTEMD_EXEC_PID=493143, confirming systemd supervision
- PATH includes .hermes/hermes-agent and node/npm tool directories
- PWD=/home/davec/.hermes

## Concepts
- systemd
- process environment variables
- Hermes gateway
- cgroup memory pressure
- /proc/[pid]/environ

## Files
- `/proc/493143/environ`

_Importance: 5 · Confidence: 1_
