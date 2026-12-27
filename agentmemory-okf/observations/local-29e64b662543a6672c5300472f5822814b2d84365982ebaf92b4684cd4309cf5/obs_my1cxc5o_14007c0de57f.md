---
type: CommandRun
title: Grep for session references in TypeScript source files
description: Ran grep -rn "sessions" /opt/mcp/agentmemory/src --include=*.ts -l | head -20
resource: agentmemory://observation/obs_my1cxc5o_14007c0de57f
tags: ["grep file search", "session management", "TypeScript source code", "commandrun"]
timestamp: 2026-12-24T09:26:26.508312+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

A terminal search was executed to locate all TypeScript files referencing "sessions" in the agentmemory source tree. The command completed successfully and returned 20 files, indicating sessions are referenced across configuration, CLI, trigger, and function modules. This establishes the scope of session-related code in the project.

## Facts
- Command: grep -rn "sessions" /opt/mcp/agentmemory/src --include=*.ts -l | head -20
- Exit code: 0, no error, duration 1952 ms
- 20 TypeScript files matched the search term "sessions"
- Matched files span config, cli, triggers, and functions directories under /opt/mcp/agentmemory/src

## Concepts
- grep file search
- session management
- TypeScript source code

## Files
- `/opt/mcp/agentmemory/src/config.ts`
- `/opt/mcp/agentmemory/src/cli.ts`
- `/opt/mcp/agentmemory/src/cli/connect/guidelines.ts`
- `/opt/mcp/agentmemory/src/cli/onboarding.ts`
- `/opt/mcp/agentmemory/src/triggers/api.ts`
- `/opt/mcp/agentmemory/src/triggers/events.ts`
- `/opt/mcp/agentmemory/src/functions/context.ts`
- `/opt/mcp/agentmemory/src/functions/summary-state.ts`
- `/opt/mcp/agentmemory/src/functions/smart-search.ts`
- `/opt/mcp/agentmemory/src/functions/export-import.ts`
- `/opt/mcp/agentmemory/src/functions/compress.ts`
- `/opt/mcp/agentmemory/src/functions/skill-extract.ts`
- `/opt/mcp/agentmemory/src/functions/evict.ts`
- `/opt/mcp/agentmemory/src/functions/facets.ts`
- `/opt/mcp/agentmemory/src/functions/verify.ts`
- `/opt/mcp/agentmemory/src/functions/file-index.ts`
- `/opt/mcp/agentmemory/src/functions/replay.ts`
- `/opt/mcp/agentmemory/src/functions/auto-forget.ts`
- `/opt/mcp/agentmemory/src/functions/patterns.ts`
- `/opt/mcp/agentmemory/src/functions/observe.ts`

_Importance: 4 · Confidence: 1_
