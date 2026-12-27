---
type: CommandRun
title: Node and asar version check in desktop app directory
description: Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd8zz8l_8a3f001044b9
tags: ["Node.js version check", "npm exec", "npx package execution", "asar package", "commandrun"]
timestamp: 2026-08-28T17:51:13.698850+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a composite terminal command to check the Node.js version used by npm, search for a locally installed asar package, and check asar's version via npx. Node v20.19.1 is available, asar is not installed locally in node_modules, but asar v3.4.1 is accessible through npx.

## Facts
- npm exec -- node -v returned v20.19.1
- Local search for asar package.json in node_modules returned no results
- npx --no-install asar --version returned v3.4.1
- All three commands completed with exit code 0

## Concepts
- Node.js version check
- npm exec
- npx package execution
- asar package

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
