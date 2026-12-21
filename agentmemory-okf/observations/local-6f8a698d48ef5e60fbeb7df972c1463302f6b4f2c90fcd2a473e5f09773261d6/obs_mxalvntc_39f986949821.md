---
type: CommandRun
title: Listed agentmemory project root directory
description: ls -F ~/MCP_Local/agentmemory/ succeeded (exit 0)
resource: agentmemory://observation/obs_mxalvntc_39f986949821
tags: ["agentmemory repository layout", "pnpm monorepo", "TypeScript project structure", "vitest configuration", "commandrun"]
timestamp: 2026-12-05T16:07:18.096732+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 2
confidence: 1
---
# Summary

Explored the root of the local agentmemory MCP repository to understand its structure. The project appears to be a TypeScript/Node monorepo using pnpm, with vitest testing, documentation, and several data directories including migrated and old copies.

## Facts
- Directory ~/MCP_Local/agentmemory/ contains: AGENTS.md, CHANGELOG.md, CODE_OF_CONDUCT.md, CONTRIBUTING.md, DESIGN.md, GOVERNANCE.md, INSTALL_FOR_AGENTS.md, LICENSE, MAINTAINERS.md, README.md, READMEs/, ROADMAP.md, SECURITY.md
- Code/data dirs present: __mocks__/, agentmemory-okf/, assets/, benchmark/, data/, data.migrated/, data.old/, deploy/, dist/, docker-compose.yml, docs/, eval/, examples/, integrations/, node_modules/, packages/, plugin/, scripts/, src/, test/, website/
- Config/tooling files: iii-config.yaml, package.json, package-lock.json, pnpm-lock.yaml, tsconfig.json, tsconfig.eval.json, tsdown.config.ts, vitest.config.ts
- Uses pnpm (pnpm-lock.yaml) and vitest for testing; monorepo-like structure with packages/
- Notable stale/backup data directories: data.migrated/ and data.old/

## Concepts
- agentmemory repository layout
- pnpm monorepo
- TypeScript project structure
- vitest configuration

## Files
- `~/MCP_Local/agentmemory/package.json`
- `~/MCP_Local/agentmemory/tsconfig.json`
- `~/MCP_Local/agentmemory/vitest.config.ts`
- `~/MCP_Local/agentmemory/pnpm-lock.yaml`
- `~/MCP_Local/agentmemory/iii-config.yaml`
- `~/MCP_Local/agentmemory/docker-compose.yml`
- `~/MCP_Local/agentmemory/AGENTS.md`
- `~/MCP_Local/agentmemory/DESIGN.md`
- `~/MCP_Local/agentmemory/README.md`

_Importance: 2 · Confidence: 1_
