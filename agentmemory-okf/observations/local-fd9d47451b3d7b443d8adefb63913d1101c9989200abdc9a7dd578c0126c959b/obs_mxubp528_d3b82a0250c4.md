---
type: CommandRun
title: Inspect Hermes agent environment, process, and config files
description: Post-tool-call terminal observation on user device
resource: agentmemory://observation/obs_mxubp528_d3b82a0250c4
tags: ["Hermes agent", "profile configuration", "osascript", "environment variables", "commandrun"]
timestamp: 2026-12-19T11:17:41.216311+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes agent runtime by dumping relevant environment variables, the parent process chain, the profiles directory listing, and config file permissions. The output confirms Hermes is running detached under init via osascript, with four named profiles each having their own YAML config alongside a global config file.

## Facts
- HERMES_HOME=/Users/davec/.hermes and PWD=/Users/davec/.hermes
- PID 20842 (PPID 1) runs osascript executing /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Profiles directory contains: ctc, default, free, systems
- Global config at ~/.hermes/config.yaml and per-profile configs under ~/.hermes/profiles/*/config.yaml
- All config files have -rw------- permissions owned by davec:staff, dated Dec 19 02:34
- Command exit code 0, duration 85ms, no error

## Concepts
- Hermes agent
- profile configuration
- osascript
- environment variables

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ctc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
