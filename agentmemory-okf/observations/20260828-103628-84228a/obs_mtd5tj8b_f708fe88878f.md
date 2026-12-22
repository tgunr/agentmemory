---
type: CommandRun
title: Verified Hermes desktop app.asar contains recent changes
description: Checked build at $HOME/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
resource: agentmemory://observation/obs_mtd5tj8b_f708fe88878f
tags: ["electron asar archive", "app.asar", "desktop app build verification", "commandrun"]
timestamp: 2026-08-28T16:22:14.166084+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Verified that the Hermes desktop build's app.asar exists and contains the iconOnly changes in the connection-switcher. The asar was successfully extracted and searched, confirming the changes are present in the packaged build. The package structure includes /dist with static assets.

## Facts
- app.asar exists at release/mac-arm64/Hermes.app/Contents/Resources/app.asar (8,824,431 bytes)
- Extracted asar contains iconOnly reference in connection-switcher assets (CHANGES PRESENT)
- Top-level structure includes /dist directory with electron assets (js, woff2, png)
- Command completed with exit code 0

## Concepts
- electron asar archive
- app.asar
- desktop app build verification

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
