---
type: CommandRun
title: Inspected hermes-agent terminal_backends env_passthrough module
description: Ran terminal commands via execute_code to list backends and grep env_passthrough.py
resource: agentmemory://observation/obs_mxymvm6g_e60543409eff
tags: ["env passthrough", "sandboxed environment variable forwarding", "credential blocklist GHSA-rhgp-j443-p4rf", "env_passthrough.py", "commandrun"]
timestamp: 2026-12-22T11:41:43.816962+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Executed Python via hermes_tools.terminal to list the terminal_backends directory and grep env_passthrough.py for environment variable forwarding logic. The output confirms env_passthrough.py implements a config-based allowlist for sandboxed children, blocks Hermes provider credentials (GHSA-rhgp-j443-p4rf), and exposes register_env_passthrough and is_env_passthrough functions. This is investigative reconnaissance into how Hermes forwards environment variables into terminal sandboxes.

## Facts
- Directory listing of ~/.hermes/hermes-agent/terminal_backends/ shows backends.py, config.py, env_passthrough.py, environment.py, local.py, modal.py, and others
- env_passthrough.py defines register_env_passthrough(var_names) which registers allowed env var names for sandboxed environments
- Hermes-managed provider credentials are rejected by env_passthrough logic, referencing GHSA-rhgp-j443-p4rf
- Config-based allowlist loads from config.yaml key terminal.env_passthrough, cached per home_key
- is_env_passthrough(var_name) function exists to check if a var is in the passthrough allowlist
- Command completed successfully with duration_ms 7006 and no error

## Concepts
- env passthrough
- sandboxed environment variable forwarding
- credential blocklist GHSA-rhgp-j443-p4rf
- env_passthrough.py

## Files
- `~/.hermes/hermes-agent/terminal_backends/env_passthrough.py`
- `~/.hermes/hermes-agent/terminal_backends/`

_Importance: 5 · Confidence: 1_
