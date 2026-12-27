---
type: CommandRun
title: Desktop macOS dist build failed after successful vite build
description: npm run dist:mac exited 1 in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd93u2d_1e45bea70176
tags: ["npm run build", "npm run dist", "macOS desktop app packaging", "vite build", "commandrun"]
timestamp: 2026-08-28T17:54:13.619232+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The terminal ran a vite build followed by the macOS distribution script for the desktop app. The vite build succeeded with exit code 0 and confirmed dist assets exist, but npm run dist:mac failed with exit code 1 during the builder step, preventing macOS package creation.

## Facts
- vite build exited with code 0
- assert-dist-built confirmed dist/index.html and assets present
- npm run dist:mac exited with code 1
- npm failed running sh -c npm run build && npm run builder -- --mac
- build logs written to /tmp/hb-final-build.log and /tmp/hb-final-dist.log

## Concepts
- npm run build
- npm run dist
- macOS desktop app packaging
- vite build

## Files
- `/tmp/hb-final-build.log`
- `/tmp/hb-final-dist.log`

_Importance: 5 · Confidence: 1_
