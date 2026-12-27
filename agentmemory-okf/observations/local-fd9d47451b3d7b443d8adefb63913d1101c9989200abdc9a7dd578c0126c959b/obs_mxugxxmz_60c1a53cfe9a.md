---
type: CommandRun
title: workerEnvironment references in compose-project.ts
description: Grep for AGENTMEMORY_WORKER_ENV_ALLOWLIST and workerEnvironment in src/cli
resource: agentmemory://observation/obs_mxugxxmz_60c1a53cfe9a
tags: ["Docker compose environment variables", "workerEnvironment", "NodeJS.ProcessEnv", "commandrun"]
timestamp: 2026-12-19T13:44:29.579960+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command searched src/cli/compose-project.ts for AGENTMEMORY_WORKER_ENV_ALLOWLIST and workerEnvironment usage. The results show how worker environment variables are threaded into Docker compose generation, including typed ProcessEnv, state save interval configuration, explicit env entries, and PATH fallback behavior.

## Facts
- workerEnvironment is typed as NodeJS.ProcessEnv at line 251 of src/cli/compose-project.ts
- AGENTMEMORY_STATE_SAVE_INTERVAL_MS is read from workerEnvironment at line 330
- explicitWorkerEnvironment is built via Object.entries(options.workerEnvironment ?? {}) at line 366
- PATH falls back to process.env.PATH when workerEnvironment.PATH is unset at line 374
- Command exit code was 0; output showed 5 matching lines across compose-project.ts

## Concepts
- Docker compose environment variables
- workerEnvironment
- NodeJS.ProcessEnv

## Files
- `/opt/mcp/agentmemory/src/cli/compose-project.ts`

_Importance: 4 · Confidence: 1_
