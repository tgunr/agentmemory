---
type: CommandRun
title: Checked Bun/Node/npm versions and lockfile in hermes-agent
description: Terminal inspection of /Users/davec/.hermes/hermes-agent environment
resource: agentmemory://observation/obs_muo3es9h_34c4d0d413fb
tags: ["Bun runtime", "Node.js", "npm", "dependency lockfile", "commandrun"]
timestamp: 2026-09-30T12:39:57.074928+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 2
confidence: 1
---
# Summary

A terminal check confirmed the hermes-agent project has Bun 1.3.14 and Node.js 26.7.0 available, with npm installed alongside that Node toolchain. The project directory contains package.json but no bun.lock. This environment detail matters for choosing the correct package manager and runtime for subsequent commands.

## Facts
- Working directory was /Users/davec/.hermes/hermes-agent
- bun resolves to /opt/homebrew/bin/bun and reports version 1.3.14
- node resolves to /Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin/node and reports v26.7.0
- npm resolves to /Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin/npm
- package.json exists in the directory; bun.lock is absent, causing the ls command to exit with code 1

## Concepts
- Bun runtime
- Node.js
- npm
- dependency lockfile

## Files
- `/Users/davec/.hermes/hermes-agent/package.json`

_Importance: 2 · Confidence: 1_
