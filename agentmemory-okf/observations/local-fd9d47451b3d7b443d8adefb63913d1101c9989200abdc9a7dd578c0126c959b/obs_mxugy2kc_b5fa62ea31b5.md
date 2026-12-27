---
type: CommandRun
title: Inspected agentmemory Docker Compose service generation and workerEnvironment handling
description: Ran sed and grep in /opt/mcp/agentmemory to review src/cli/compose-project.ts lines 355-375
resource: agentmemory://observation/obs_mxugy2kc_b5fa62ea31b5
tags: ["Docker Compose generation", "workerEnvironment allowlisting", "environment variable injection", "commandrun"]
timestamp: 2026-12-19T13:44:35.964153+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The agent inspected source code to understand how the agentmemory service is generated in Docker Compose YAML, particularly how workerEnvironment variables are allowlisted and merged with reserved environment variables like HOME, PATH, and AGENTMEMORY_DATA_DIR. This matters for understanding environment variable propagation to the agentmemory worker container.

## Facts
- Working directory: /opt/mcp/agentmemory
- Command: sed -n '355,375p' src/cli/compose-project.ts followed by grep -rn 'workerEnvironment:' src/cli/*.ts | head -5
- Exit code: 0, no error, duration 203ms
- Lines 355-375 define the agentmemory service in docker-compose output with worker, start_after, startup_timeout, config_name, scripts, and env_file
- workerEnvironment entries are filtered by AGENTMEMORY_WORKER_ENV_ALLOWLIST and COMPOSE_RESERVED_ENV, then sorted alphabetically
- Injected environment variables include HOME, PATH, AGENTMEMORY_DATA_DIR, and NoDefaultCurrentDirectoryInExePath on Windows

## Concepts
- Docker Compose generation
- workerEnvironment allowlisting
- environment variable injection

## Files
- `/opt/mcp/agentmemory/src/cli/compose-project.ts`

_Importance: 5 · Confidence: 1_
