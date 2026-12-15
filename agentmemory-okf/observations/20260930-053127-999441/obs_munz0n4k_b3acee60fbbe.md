---
type: CommandRun
title: Verify build tool availability
description: Checking for tsc and vite binaries in node_modules
resource: agentmemory://observation/obs_munz0n4k_b3acee60fbbe
tags: ["Node.js binaries", "TypeScript compiler", "Vite build tool", "commandrun"]
timestamp: 2026-09-30T10:36:58.770014+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 2
confidence: 1
---
# Summary

The user checked for the presence of TypeScript (tsc) and Vite binaries within the project's node_modules. This confirms that the development environment is equipped with the necessary tools for compilation and bundling.

## Facts
- tsc is available in node_modules/.bin/
- vite is available in node_modules/.bin/
- typescript/bin/ contains tsc and tsserver

## Concepts
- Node.js binaries
- TypeScript compiler
- Vite build tool

## Files
- `~/.hermes/hermes-agent/node_modules/.bin/tsc`
- `~/.hermes/hermes-agent/node_modules/.bin/vite`

_Importance: 2 · Confidence: 1_
