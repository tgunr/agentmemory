---
type: CommandRun
title: OPENAI_API_KEY found in compose, env, and CLI source
description: Post-tool output from terminal grep of OpenAI API key references
resource: agentmemory://observation/obs_mxugx0jz_c7f2dc13de77
tags: ["environment variable configuration", "docker compose", "CLI environment variable passthrough", "commandrun"]
timestamp: 2026-12-19T13:43:46.703225+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal grep searched three locations for OPENAI_API_KEY references. The key appears masked in the worker compose file and .env file, and is declared as a passthrough environment variable in the CLI compose project source. No secrets were exposed.

## Facts
- worker-compose.yaml line 87 contains OPENAI_API_KEY with masked value '***'
- .env line 121 contains OPENAI_API_KEY=*** (masked)
- compose-project.ts line 55 lists OPENAI_API_KEY among environment variables passed through
- Command exit code was 0 with no errors

## Concepts
- environment variable configuration
- docker compose
- CLI environment variable passthrough

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/src/cli/compose-project.ts`

_Importance: 4 · Confidence: 1_
