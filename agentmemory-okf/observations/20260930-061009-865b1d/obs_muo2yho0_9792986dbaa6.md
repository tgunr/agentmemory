---
type: CommandRun
title: Verified prettier/eslint installed and inspected .prettierrc
description: hermes-agent project formatting tooling check
resource: agentmemory://observation/obs_muo2yho0_9792986dbaa6
tags: ["Prettier configuration", "ESLint", "code formatting", "commandrun"]
timestamp: 2026-09-30T12:27:16.846015+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

The agent checked that prettier and eslint are available in the hermes-agent project's node_modules and read the .prettierrc file to confirm the project's code formatting rules. This establishes the linting and formatting standards used by the codebase.

## Facts
- eslint and prettier binaries exist in ~/.hermes/hermes-agent/node_modules/.bin
- .prettierrc config: printWidth 120, semi false, singleQuote true, tabWidth 2, trailingComma none, arrowParens avoid, bracketSpacing true, endOfLine auto, useTabs false
- Command exited with code 0; cwd was /Users/davec/.hermes/hermes-agent

## Concepts
- Prettier configuration
- ESLint
- code formatting

## Files
- `/Users/davec/.hermes/hermes-agent/.prettierrc`

_Importance: 2 · Confidence: 1_
