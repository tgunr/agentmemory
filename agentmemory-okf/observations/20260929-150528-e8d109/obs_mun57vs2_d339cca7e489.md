---
type: CommandRun
title: TypeScript type check blocked by tsconfig conflict
description: Terminal command in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mun57vs2_d339cca7e489
tags: ["TypeScript", "tsconfig.json", "npx package execution", "security threat intelligence scan", "commandrun"]
timestamp: 2026-09-29T20:42:48.096884+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

The agent attempted to run TypeScript type checking via npx in the desktop application directory. The command failed with TS5112 because specifying files on the command line conflicts with an existing tsconfig.json. A medium-severity security scan about incomplete threat intelligence for the typescript package required user approval before the command could run.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Command: npx -y typescript@latest tsc --noEmit --skipLibCheck with output piped to head
- TypeScript error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline; suggested using --ignoreConfig
- Security scan MEDIUM: Tirith could not complete threat-intelligence check for package 'typescript' (constraint 'latest' outside supported proof grammar; ecosyste.ms metadata lookup deadline exhausted)
- Command required user approval before execution despite incomplete verification
- Exit code: 0

## Concepts
- TypeScript
- tsconfig.json
- npx package execution
- security threat intelligence scan

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/tsconfig.json`

_Importance: 4 · Confidence: 1_
