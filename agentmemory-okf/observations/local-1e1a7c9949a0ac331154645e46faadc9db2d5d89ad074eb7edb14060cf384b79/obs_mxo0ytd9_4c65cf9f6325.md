---
type: Error
title: execute_code blocked by security policy
description: Unattended cron session attempt
resource: agentmemory://observation/obs_mxo0ytd9_4c65cf9f6325
tags: ["security policy enforcement", "unattended execution", "code execution sandbox", "cron mode security", "error"]
timestamp: 2026-12-15T01:30:39.789402+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 7
confidence: 1
---
# Summary

An attempt was made to run a discovery script via `execute_code` during a cron job. The system blocked the execution to prevent arbitrary code execution in an unattended environment, citing security risks related to subprocess calls and lack of user approval.

## Facts
- The tool call attempted to use `execute_code` to run a Python script containing multiple terminal commands via `hermes_tools.terminal`.
- Commands aimed to inspect `himalaya` version, `~/.config/himalaya/config.toml`, and `~/.hermes/cron/` directories.
- The execution was blocked because `execute_code` can bypass shell-string approval checks and is disallowed in unattended cron modes without specific configuration.

## Concepts
- security policy enforcement
- unattended execution
- code execution sandbox
- cron mode security

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/cron/`
- `~/.hermes/profiles/default/cron/`

_Importance: 7 · Confidence: 1_
