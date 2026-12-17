---
type: CommandRun
title: Inspect package.json scripts and environment
description: Checking desktop app build scripts and Node/pnpm versions
resource: agentmemory://observation/obs_mwjcgnsn_cedd75ebc8d2
tags: ["pnpm scripts", "macOS build pipeline", "package.json scripts", "commandrun"]
timestamp: 2026-11-16T14:13:54.928417+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 4
confidence: 1
---
# Summary

The user investigated the build commands for the desktop application to understand how macOS distributions are generated. They also verified the available runtime environments, confirming pnpm, node, and npm are correctly configured in the Hermes tool directory.

## Facts
- package.json contains 'pack' and 'dist:mac' scripts using pnpm
- dist:mac command: pnpm run build && pnpm run builder --mac
- pnpm path: /Users/davec/.hermes/tools/pnpm-12.15.0-darwin-arm64/pnpm
- Node version: v22.22.3
- npm version: 10.9.8

## Concepts
- pnpm scripts
- macOS build pipeline
- package.json scripts

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 4 · Confidence: 1_
