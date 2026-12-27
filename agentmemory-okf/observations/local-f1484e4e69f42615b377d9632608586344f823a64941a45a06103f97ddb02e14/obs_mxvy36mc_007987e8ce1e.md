---
type: CommandRun
title: Inspected standalone.mjs bundle header and import count
description: File: /Volumes/AI/agentmemory/dist/standalone.mjs
resource: agentmemory://observation/obs_mxvy36mc_007987e8ce1e
tags: ["Node.js ESM bundle", "InMemoryKV persistence", "launchd GUI session", "commandrun"]
timestamp: 2026-12-20T14:32:14.146859+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 2
confidence: 1
---
# Summary

Inspected the first 600 bytes of the standalone.mjs distribution bundle to confirm it is a Node.js ESM entrypoint with a shebang, a small number of top-level imports, and inlined source regions such as InMemoryKV. Also verified the user's macOS launchd GUI session (gui/501) is a login session. Useful for confirming bundle structure and runtime environment.

## Facts
- File begins with #!/usr/bin/env node shebang and imports from node:fs, node:path, node:os
- grep -c '^import ' returned 4 (top-level import statements)
- Bundle contains inlined src/mcp/in-memory-kv.ts region (InMemoryKV class with persistPath and Map store)
- launchctl gui/501 session is type=login with handle 100002

## Concepts
- Node.js ESM bundle
- InMemoryKV persistence
- launchd GUI session

## Files
- `/Volumes/AI/agentmemory/dist/standalone.mjs`

_Importance: 2 · Confidence: 1_
