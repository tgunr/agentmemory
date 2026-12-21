---
type: FileRead
title: Hermes Agent Quick Commands Documentation
description: Viewed references/quick-commands.md for hermes-agent skill
resource: agentmemory://observation/obs_mta02uul_ae5ceaf55541
tags: ["Quick commands configuration", "Hermes agent security", "YAML configuration", "fileread"]
timestamp: 2026-08-26T11:18:12.907116+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

Read the quick-commands.md reference file from the hermes-agent skill. It documents how to configure zero-token shell commands in ~/.hermes/config.yaml, explains the deliberate absence of a /shell command for cross-platform security, and lists configuration syntax, gotchas, and alternatives.

## Facts
- Quick commands are defined in ~/.hermes/config.yaml under the quick_commands section and run without LLM involvement (zero-token commands)
- Hermes intentionally omits a /shell command for security, especially on messaging platforms where arbitrary shell execution would be dangerous
- Config format supports type: exec (shell command) and type: alias (rewrites to another slash command)
- Commands timeout after 30 seconds and require /reset to appear after being added
- Quick commands take priority over skill commands and can shadow them
- Alternatives to /shell include asking the agent, /tool terminal, hermes --yolo, and hermes chat -q

## Concepts
- Quick commands configuration
- Hermes agent security
- YAML configuration

## Files
- `references/quick-commands.md`

_Importance: 3 · Confidence: 1_
