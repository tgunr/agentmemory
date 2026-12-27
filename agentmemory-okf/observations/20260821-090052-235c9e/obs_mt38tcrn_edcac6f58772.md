---
type: CommandRun
title: Hermes config queried via curl piped to python3
description: Local Hermes server on port 57206 returned empty config; security flagged pipe-to-interpreter
resource: agentmemory://observation/obs_mt38tcrn_edcac6f58772
tags: ["command execution", "security scan", "pipe to interpreter", "Hermes config", "local API", "commandrun"]
timestamp: 2026-08-21T17:48:22.877654+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

A terminal command fetched the Hermes configuration from a local server on port 57206 and parsed it with python3. The returned config contained no profile, no quick_commands keys, and no "optimize" key. Although the security scan flagged the curl-to-python3 pipe as HIGH risk for executing uninspected content, the command was auto-approved by smart approval.

## Facts
- Command: curl -s http://127.0.0.1:57206/hermes/config | python3 -c "..." to parse JSON config
- Output: profile: None, quick_commands keys: [], optimize: NOT FOUND
- Exit code: 0, no error output
- Security scan flagged command as HIGH severity: pipes curl output directly to python3 interpreter without inspection
- Command auto-approved by smart approval despite security flag

## Concepts
- command execution
- security scan
- pipe to interpreter
- Hermes config
- local API

_Importance: 4 · Confidence: 1_
