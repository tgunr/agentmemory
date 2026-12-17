---
type: Search
title: Search for pnpm usage in desktop package.json
description: Checking package management and script patterns in the desktop app
resource: agentmemory://observation/obs_mwjcgo2o_1451c9d6e121
tags: ["pnpm", "monorepo scripts", "package management", "electron build pipeline", "search"]
timestamp: 2026-11-16T14:13:55.291875+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 5
confidence: 1
---
# Summary

Searched for "pnpm" within the desktop package.json to understand the project's package management workflow. The results confirm that pnpm is the mandatory package manager and reveal the structure of the build, test, and distribution scripts.

## Facts
- The project strictly uses pnpm; npm is explicitly refused in the scripts.
- Scripts require running `pnpm install --frozen-lockfile` at the repository root.
- The desktop app uses a monorepo/workspace-like structure with sub-scripts for renderer and electron components.
- Build and distribution commands (`dist`, `pack`, `dist:mac`, etc.) rely heavily on pnpm orchestration.

## Concepts
- pnpm
- monorepo scripts
- package management
- electron build pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 5 · Confidence: 1_
