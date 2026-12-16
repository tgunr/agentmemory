---
type: CommandRun
title: Inspect environment variables and hermes help
description: Checking for API keys and compaction command availability
resource: agentmemory://observation/obs_mv0t16pz_69fa29c8d43a
tags: ["environment variables", "API key management", "CLI help commands", "commandrun"]
timestamp: 2026-10-09T10:10:26.752643+00:00
source: agentmemory
session_id: 20261009_030534_37b4eb
importance: 3
confidence: 1
---
# Summary

The user inspected the presence and structure of API keys (JEVMODEL and TYPESAFE) and attempted to find compaction instructions for the hermes tool. The investigation confirmed the environment setup but revealed that 'help' is not a valid sub-command for hermes.

## Facts
- JEVMODEL_API_KEY length is 67; prefix is sk-a4856
- TYPESAFE_API_KEY is present in the environment
- Environment variables are sourced from ~/.hermes/.env
- The command 'hermes help' is invalid; use 'hermes --help'

## Concepts
- environment variables
- API key management
- CLI help commands

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
