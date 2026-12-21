---
type: FileRead
title: CLI quick command exec/alias handling in cli.py
description: Read lines 12330-12385 of hermes-agent cli.py
resource: agentmemory://observation/obs_mt32hyj7_a5b4ba4c7aff
tags: ["subprocess execution", "command aliasing", "environment sanitization", "credential redaction", "CLI slash commands", "fileread"]
timestamp: 2026-08-21T14:51:33.518904+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

Read the CLI quick command dispatcher showing how user-defined exec and alias commands from config.yaml are handled. Exec commands execute in a sanitized subprocess environment with output redaction to prevent API key leakage, while alias commands transform and reprocess the command. This is security-sensitive shell execution code running in the CLI process that holds all API keys.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py, lines 12330-12385
- Quick commands of type "exec" run via subprocess.run with shell=True, 30s timeout, and sanitized environment
- Environment sanitized by build_subprocess_env() from tools.environments.local to prevent credential leakage
- Command output is redacted by redact_sensitive_text() from agent.redact before console printing
- Windows console flashing suppressed via windows_hide_flags() from hermes_cli._subprocess_compat
- Quick commands of type "alias" rewrite the command and recursively call self.process_command()
- Plugin-registered slash commands are checked after quick command matching

## Concepts
- subprocess execution
- command aliasing
- environment sanitization
- credential redaction
- CLI slash commands

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_
