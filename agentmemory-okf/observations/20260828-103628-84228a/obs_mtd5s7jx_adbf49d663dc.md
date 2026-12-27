---
type: Error
title: Electron macOS build failed during dist:mac
description: hermes@0.17.0 desktop app build failure
resource: agentmemory://observation/obs_mtd5s7jx_adbf49d663dc
tags: ["Electron builder", "npm build failure", "macOS packaging", "error"]
timestamp: 2026-08-28T16:21:12.373668+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 6
confidence: 1
---
# Summary

The macOS distribution build for the Hermes desktop Electron app (v0.17.0) failed during the electron-builder step after the initial build completed. The failure appears related to a network/pipe startup issue ("User startup complete", node:net Pipe error), causing the builder lifecycle script to exit with code 1.

## Facts
- Command: cd ~/.hermes/hermes-agent/apps/desktop && npm run dist:mac
- npm run build succeeded then npm run builder -- --mac failed
- npm error code 1 at /Users/davec/.hermes/hermes-agent/apps/desktop
- Underlying error includes "User startup complete" and "Pipe.<anonymous> (node:net:343:12)"
- Builder invoked via cross-env NODE_OPTIONS=--max-old-space-size=16384 node scripts/run-electron-builder.mjs --mac

## Concepts
- Electron builder
- npm build failure
- macOS packaging

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 6 · Confidence: 1_
