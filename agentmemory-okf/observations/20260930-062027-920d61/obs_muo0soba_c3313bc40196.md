---
type: CommandRun
title: Inspect NODE_OPTIONS and Hermes Desktop Configuration
description: Debugging environment variables and launch scripts
resource: agentmemory://observation/obs_muo0soba_c3313bc40196
tags: ["environment variables", "NODE_OPTIONS", "Electron development", "heap memory configuration", "commandrun"]
timestamp: 2026-09-30T11:26:46.290810+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to audit how NODE_OPTIONS is set in the current shell and how the Hermes Desktop application manages this variable in its scripts and package configurations. This is likely part of debugging environment variable leakage or conflicts in the Electron environment.

## Facts
- Current NODE_OPTIONS is set to [--max-old-space-size=8192]
- NODE_ENV is set to production
- Desktop package.json uses NODE_OPTIONS=--cpu-prof for certain profiles
- Scripts like bundle-electron-main.test.mjs explicitly manipulate or check NODE_OPTIONS

## Concepts
- environment variables
- NODE_OPTIONS
- Electron development
- heap memory configuration

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/apps/desktop/scripts/bundle-electron-main.test.mjs`
- `~/.hermes/hermes-agent/apps/desktop/scripts/run-electron-builder.mjs`

_Importance: 4 · Confidence: 1_
