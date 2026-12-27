---
type: CommandRun
title: Inspected AgentMemory plugin secret and profile home logic
description: Grep of _environment_value in agentmemory/__init__.py
resource: agentmemory://observation/obs_mxvxfs95_0d8c4cf4e365
tags: ["Hermes AgentMemory", "secret scope", "scoped credentials", "perfil de Hermes", "ambiente Hermes", "commandrun"]
timestamp: 2026-12-20T14:14:02.439885+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed a grep via Hermes terminal to read the _environment_value, _active_home, and _profile_home functions in the AgentMemory plugin. The code shows that secret access depends on agent.secret_scope.get_secret, and profile home resolution is gated on the active Hermes secret scope, raising errors when scoped credentials are unavailable.

## Facts
- _environment_value(name) imports get_secret from agent.secret_scope and raises RuntimeError if Hermes scoped credential access is unavailable
- _active_home() imports get_hermes_home from hermes_constants, falling back to HERMES_HOME env var or ~/.hermes
- _profile_home() validates that the active Hermes profile secret scope is present, raising RuntimeError if AgentMemory requires it but none is active
- _profile_home() resolves scoped_home via current_secret_scope_home() and compares it to the active home path
- Source file: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py, lines 130-155

## Concepts
- Hermes AgentMemory
- secret scope
- scoped credentials
- perfil de Hermes
- ambiente Hermes

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 5 · Confidence: 1_
