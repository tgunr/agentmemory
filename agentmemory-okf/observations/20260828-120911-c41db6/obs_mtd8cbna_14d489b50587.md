---
type: CommandRun
title: Desktop Vite build succeeded but dist:mac packaging failed
description: npm run dist:mac in apps/desktop exited 1
resource: agentmemory://observation/obs_mtd8cbna_14d489b50587
tags: ["vite build", "electron-builder", "mac packaging", "npm workspace", "commandrun"]
timestamp: 2026-08-28T17:32:50.035765+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The Vite frontend build for the desktop app succeeded and dist assets were verified, but the subsequent macOS packaging step (dist:mac) failed. The captured log only shows npm's wrapper failure, so the underlying electron-builder error still needs to be inspected from /tmp/hb-dist.log.

## Facts
- vite build completed successfully (exit code 0)
- assert-dist-built confirmed dist/index.html and assets present
- npm run dist:mac failed with exit code 1
- npm error reported workspace hermes@0.17.0 at apps/desktop
- failed command was: npm run build && npm run builder -- --mac
- no electron-builder root-cause error was captured by the grep filter

## Concepts
- vite build
- electron-builder
- mac packaging
- npm workspace

## Files
- `/tmp/hb-build.log`
- `/tmp/hb-dist.log`

_Importance: 5 · Confidence: 1_
