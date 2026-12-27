---
type: CommandRun
title: Verified Hermes desktop dist bundle vs ASAR extraction
description: Ran in /Users/davec/.hermes/hermes-agent/apps/desktop comparing build output to extracted app.asar
resource: agentmemory://observation/obs_mtd65shz_05263d7e50b8
tags: ["ASAR archive extraction", "Electron app bundling", "desktop app build verification", "Hermes desktop", "commandrun"]
timestamp: 2026-08-28T16:31:46.051974+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Compared the source-of-truth dist JS bundle against a freshly extracted ASAR for the Hermes desktop app. The dist bundle contains iconOnly twice, the pb-1.5 pt-0.5 class, and zero gateway-switcher references. ASAR extraction succeeded but the expected assets/index-*.js file was absent from /tmp/asar-v2, preventing the same checks from running on the extracted archive.

## Facts
- dist bundle iconOnly count: 2
- dist bundle found class: pb-1.5 pt-0.5
- dist bundle gateway-switcher widget refs: 0
- ASAR path: release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- ASAR extraction to /tmp/asar-v2 succeeded
- ASAR extracted assets/index-*.js not found; grep failed with No such file or directory

## Concepts
- ASAR archive extraction
- Electron app bundling
- desktop app build verification
- Hermes desktop

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `dist/assets/index-*.js`
- `/tmp/asar-v2`

_Importance: 5 · Confidence: 1_
