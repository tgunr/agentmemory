---
type: CommandRun
title: TypeScript and ESLint validation blocked by security scan
description: Terminal command on desktop app blocked by Tirith threat intelligence
resource: agentmemory://observation/obs_muo2vnuc_a0b55c086d70
tags: ["TypeScript type checking", "ESLint linting", "package threat intelligence", "single-query mode", "Tirith security scan", "commandrun"]
timestamp: 2026-09-30T12:25:04.881574+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The agent attempted to run TypeScript type checking and ESLint linting on session context files in the desktop app. The command was blocked by a security scan because Tirith could not complete threat intelligence checks for the eslint package within time limits. The block occurred because single-query mode does not allow dangerous commands without user approval.

## Facts
- Command attempted: npx tsc -p . --noEmit followed by npx eslint on src/store/session-context.ts and src/store/session-context.test.ts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- Blocked by security scan with MEDIUM threat level
- Tirith could not complete threat-intelligence checks for package 'eslint'
- OSV lookup deadline exhausted; ecosyste.ms metadata lookup deadline exhausted
- Single-query mode (-q) requires user approval for dangerous commands
- Suggested fix: set approvals.single_query_mode: approve in config.yaml
- Exit code: -1, status: blocked

## Concepts
- TypeScript type checking
- ESLint linting
- package threat intelligence
- single-query mode
- Tirith security scan

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `src/store/session-context.ts`
- `src/store/session-context.test.ts`

_Importance: 5 · Confidence: 1_
