---
type: Search
title: Build scripts found in agentmemory package.json files
description: Searched package.json for build/tsdown/scripts in /Users/davec/MCP_Local/agentmemory
resource: agentmemory://observation/obs_mt5kgalg_eeff6007167d
tags: ["package.json scripts", "tsdown bundler", "Next.js build", "dist output layout", "asset copying during build", "search"]
timestamp: 2026-08-23T08:49:41.282298+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

The search revealed that the main agentmemory package builds with tsdown and then bundles config files and viewer static assets into the dist output, while the website subproject uses a standard Next.js build. This clarifies the build pipeline and output layout relevant for packaging or deployment work.

## Facts
- Search matched 5 occurrences across two package.json files in /Users/davec/MCP_Local/agentmemory
- /Users/davec/MCP_Local/agentmemory/package.json line 19 defines a "scripts" object and line 20 defines "build": tsdown is run first, then iii-config.yaml, iii-config.docker.yaml, docker-compose.yml and .env.example are copied into dist/ (each copy guarded with 2>/dev/null || true), then dist/viewer is created and src/viewer/index.html plus src/viewer/favicon.svg are copied into it
- /Users/davec/MCP_Local/agentmemory/package.json line 81 pins tsdown at ^0.21.10 as the bundler
- /Users/davec/MCP_Local/agentmemory/website/package.json line 10 sets build to "next build" (Next.js)

## Concepts
- package.json scripts
- tsdown bundler
- Next.js build
- dist output layout
- asset copying during build

## Files
- `/Users/davec/MCP_Local/agentmemory/package.json`
- `/Users/davec/MCP_Local/agentmemory/website/package.json`

_Importance: 5 · Confidence: 1_
