---
type: CommandRun
title: Hermes gateway LaunchAgent config and install location
description: Inspected plist ProgramArguments and hermes binary path
resource: agentmemory://observation/obs_mtbjxij5_15fa6e612b52
tags: ["LaunchAgent plist", "hermes CLI", "pyenv shim", "ProgramArguments", "commandrun"]
timestamp: 2026-08-27T13:21:42.157512+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

Ran a terminal command in ~/.hermes/hermes-agent to inspect the Hermes gateway LaunchAgent plist ProgramArguments and locate the hermes executable. The plist launches hermes_cli.stderr_timestamp via the project's venv python with an error log path, and hermes is available through a pyenv shim.

## Facts
- LaunchAgent plist at /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- ProgramArguments uses venv python: /Users/davec/.hermes/hermes-agent/.venv/bin/python
- Module entry point: hermes_cli.stderr_timestamp with --error-log /Users/davec/.hermes/logs/gateway.error.log
- hermes CLI resolves to pyenv shim at /Users/davec/.pyenv/shims/hermes
- Command exit code 0, no error

## Concepts
- LaunchAgent plist
- hermes CLI
- pyenv shim
- ProgramArguments

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.pyenv/shims/hermes`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
