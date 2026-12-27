---
type: CommandRun
title: Inspected compose-project.ts path config and env allowlist
description: terminal command in /opt/mcp/agentmemory
resource: agentmemory://observation/obs_mxugxqft_9068978bc806
tags: ["environment variable allowlist", "compose project configuration", "CLI worker paths", "LLM provider configuration", "commandrun"]
timestamp: 2026-12-19T13:44:20.249674+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

The agent inspected lines 40-75 of compose-project.ts, revealing a path-building helper for compose worker files and a comprehensive environment variable allowlist passed to workers. This matters because it defines which LLM provider secrets and AgentMemory runtime flags are exposed to the compose worker process.

## Facts
- Executed `sed -n '40,75p' src/cli/compose-project.ts` in /opt/mcp/agentmemory; exit code 0, status ok, duration 188ms
- Code defines compose worker paths under dataDir/compose: directory, file (worker-compose.yaml), stateDir, logFile (compose-daemon.log), configDir
- AGENTMEMORY_WORKER_ENV_ALLOWLIST is a Set of environment variable names permitted for worker processes
- Allowlist covers LLM/embedding providers: OpenAI, Anthropic, Gemini, Voyage, Cohere, OpenRouter, Ollama, MiniMax, plus AGENTMEMORY_* runtime flags
- Notable allowlist entries include AGENTMEMORY_AUTO_COMPRESS, AGENTMEMORY_SESSION_SWEEP_ENABLED, AGENTMEMORY_AUDIT_RETENTION_MONTHS, AGENTMEMORY_STATE_SAVE_INTERVAL_MS

## Concepts
- environment variable allowlist
- compose project configuration
- CLI worker paths
- LLM provider configuration

## Files
- `/opt/mcp/agentmemory/src/cli/compose-project.ts`

_Importance: 4 · Confidence: 1_
