---
type: CommandRun
title: Inspected package.json and AGENTS.md header
description: Ran terminal command to read project manifest and agent instructions
resource: agentmemory://observation/obs_mxezzjt2_0bc36268928e
tags: ["package.json inspection", "project stack inventory", "Vite React monorepo", "TanStack Stack", "better-auth", "commandrun"]
timestamp: 2026-12-08T17:53:18.854461+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to cat package.json and display the first 40 lines of AGENTS.md. The package.json output revealed a React 19 + Vite application using the TanStack Stack, better-auth, PGlite/Kysely/pg for data, and Radix UI for components. The AGENTS.md content was not visible due to output truncation.

## Facts
- Project name is app-builder-workspace, private, type module
- Key dependencies: React 19.2.0, TanStack Router/Query/Start/Table, better-auth ~1.6.30, @electric-sql/pglite ^0.5.4, kysely ^0.28.5, pg ^8.16.3, Radix UI components, Tailwind CSS Vite
- Overrides nf3 to version 0.3.17
- Scripts include dev (Vite on port 8080), build (Vite + db:migrate), db:migrate via scripts/migrate.mjs, typecheck, test via node --test, lint, format
- Command also targeted head -40 of /Volumes/www/html/only/AGENTS.md but output was truncated before AGENTS.md content appeared
- Working directory path: /Volumes/www/html/only

## Concepts
- package.json inspection
- project stack inventory
- Vite React monorepo
- TanStack Stack
- better-auth

## Files
- `/Volumes/www/html/only/package.json`
- `/Volumes/www/html/only/AGENTS.md`

_Importance: 5 · Confidence: 1_
