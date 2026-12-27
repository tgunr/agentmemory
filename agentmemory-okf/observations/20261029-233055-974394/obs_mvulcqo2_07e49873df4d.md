---
type: CommandRun
title: Located pytest in Hermes agent virtualenv
description: Diagnostic shell command searched ~/.hermes for pytest and listed installed Hermes tool binaries.
resource: agentmemory://observation/obs_mvulcqo2_07e49873df4d
tags: ["pytest discovery", "Python virtualenv", "Hermes agent toolchain", "shell filesystem search", "commandrun"]
timestamp: 2026-10-30T06:28:34.175990+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

A diagnostic shell command searched for pytest under ~/.hermes and listed tool entries in ~/.hermes/tools. It found a project virtualenv pytest at /Users/davec/.hermes/hermes-agent/.venv/bin/pytest. This confirms the available test runner and several Hermes toolchain binaries.

## Facts
- The command ran from ~/.hermes/hermes-agent and exited with code 0.
- ~/.hermes/tools contains agent-browser-0.26.0-darwin-arm64, chromium-1208, cua-driver-0.21.0-darwin-arm64, facts.json, ffmpeg-9.0.1-darwin-arm64, llamacpp-metal-10964-darwin-arm64, node-26.12.1-darwin-arm64, node-26.7.0-darwin-arm64, npm-12.0.2-darwin-arm64, and python-3.14.7+202****0901-darwin-arm64.
- The only pytest path returned by the bounded find was /Users/davec/.hermes/hermes-agent/.venv/bin/pytest.

## Concepts
- pytest discovery
- Python virtualenv
- Hermes agent toolchain
- shell filesystem search

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/pytest`

_Importance: 3 · Confidence: 1_
