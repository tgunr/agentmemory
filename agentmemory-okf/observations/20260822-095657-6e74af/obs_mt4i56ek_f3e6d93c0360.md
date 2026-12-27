---
type: CommandRun
title: Hermes Agent version and profile directory inspection
description: Terminal command checked Hermes installation and develop profile contents
resource: agentmemory://observation/obs_mt4i56ek_f3e6d93c0360
tags: ["Hermes Agent", "CLI version check", "profile directory", "commandrun"]
timestamp: 2026-08-22T14:57:17.223779+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A terminal command verified the Hermes Agent installation and listed the develop profile directory. The output confirmed Hermes Agent v0.20.5 is installed via git at /Users/davec/.hermes/hermes-agent, running Python 3.13.2 with OpenAI SDK 2.24.0, and is up to date. The develop profile directory contains configuration files, databases, caches, and runtime state directories.

## Facts
- Hermes Agent v0.20.5 (2026.8.19) · upstream 261a4efb
- Install directory: /Users/davec/.hermes/hermes-agent; install method: git
- Python: 3.13.2; OpenAI SDK: 2.24.0; status: Up to date
- Develop profile at ~/.hermes/profiles/develop/ contains config.yaml, profile.yaml, projects.db, state.db, auth.json, and many runtime/cache directories

## Concepts
- Hermes Agent
- CLI version check
- profile directory

## Files
- `/Users/davec/.hermes/hermes-agent`
- `~/.hermes/profiles/develop/`

_Importance: 4 · Confidence: 1_
