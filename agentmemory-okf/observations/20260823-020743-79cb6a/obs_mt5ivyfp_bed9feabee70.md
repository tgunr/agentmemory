---
type: CommandRun
title: Hermes Agent version and live backend process verification
description: Terminal command run in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt5ivyfp_bed9feabee70
tags: ["Hermes Agent CLI", "process tree", "version verification", "commandrun"]
timestamp: 2026-08-23T08:05:52.786062+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

A terminal command verified the installed Hermes Agent version, confirmed the binary matches the local git checkout on branch tg-main, and inspected the live backend process tree showing a parent wrapper process and the gateway subprocess.

## Facts
- Hermes Agent v0.20.5 (2026.8.19), upstream dff84f18, local 5dd05917 (+1 carried commit)
- Install directory: /Users/davec/.hermes/hermes-agent, install method: git
- Python: 3.11.11, OpenAI SDK: 2.24.0, update available (4 commits behind)
- Binary path: /Users/davec/.hermes/hermes-agent/.venv/bin/hermes
- Git checkout HEAD: 5dd05917e88a4ffcf5fcfba64eff45c5b869eeaf, branch: tg-main
- PID 5844 (PPID 1) runs stderr_timestamp wrapper; PID 5856 (PPID 5844) runs hermes_cli.main gateway run --replace --external-supervisor

## Concepts
- Hermes Agent CLI
- process tree
- version verification

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/hermes`

_Importance: 4 · Confidence: 1_
