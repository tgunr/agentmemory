---
type: CommandRun
title: Hermes process hierarchy and launchd service investigation
description: Terminal inspection of PIDs 22207/22248 and hermes launchd labels
resource: agentmemory://observation/obs_mt5ikk4q_95b46b1716b8
tags: ["process hierarchy", "launchd services", "Hermes", "macOS process management", "commandrun"]
timestamp: 2026-08-23T07:57:01.031615+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

An investigative terminal command examined the parent process of the main Hermes process (22207), verified the existence of PID 22248, listed hermes-related launchd services, and checked whether 22207 runs under a hermes launchd label. The results show multiple hermes launchd services are registered, with ai.hermes.gateway actively running, while the inspected hermes python processes have non-hermes parents.

## Facts
- PID 22207 is python3.13 running /opt/homebrew/Caskroom/miniconda/base/bin/hermes with PPID 54544
- PID 22248 exists, running python3.13 with PPID 22247
- Four hermes launchd labels registered: ai.hermes.webui-watchdog, ai.hermes.webui, com.davec.hermes.gitautocommit, ai.hermes.gateway
- ai.hermes.gateway is active with PID 62598 and PPID 143
- PID 22207 is not shown under a direct hermes launchd parent in the inspected output

## Concepts
- process hierarchy
- launchd services
- Hermes
- macOS process management

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/hermes`
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`

_Importance: 3 · Confidence: 1_
