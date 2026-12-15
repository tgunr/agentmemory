---
type: CommandRun
title: Inspect desktop package scripts and build stamps
description: Analyzing project lifecycle and build workflows in the desktop app
resource: agentmemory://observation/obs_mxnlywav_ad5cea54fd8e
tags: ["Electron development", "pnpm scripts", "Vite renderer", "build automation", "commandrun"]
timestamp: 2026-12-14T18:30:49.351212+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The user executed a terminal command to inspect the 'scripts' section of the desktop application's package.json and search for build stamp references. This provides insight into the build, dev, and distribution pipelines for the Electron-based desktop app.

## Facts
- Project uses pnpm for package management
- Dev workflow involves concurrently running renderer (Vite) and electron processes
- Electron dev server uses HERMES_DESKTOP_DEV_SERVER env var pointing to localhost:5174
- Build process includes a 'payload' step using a Python script via node wrapper
- Search for 'desktop-build-stamp' was initiated to locate build timestamp injection points

## Concepts
- Electron development
- pnpm scripts
- Vite renderer
- build automation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 5 · Confidence: 1_
