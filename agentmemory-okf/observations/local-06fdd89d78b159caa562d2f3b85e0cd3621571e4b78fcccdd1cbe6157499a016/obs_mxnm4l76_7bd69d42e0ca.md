---
type: CommandRun
title: Investigate update mechanism and asset structure
description: Inspecting Electron app assets and searching for update/check logic
resource: agentmemory://observation/obs_mxnm4l76_7bd69d42e0ca
tags: ["Electron app structure", "API update check", "backend authority pattern", "Passive read error", "commandrun"]
timestamp: 2026-12-14T18:35:14.898414+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The user ran a series of commands to audit the Electron application's build structure and locate the implementation of the update checking system. This helps identify how the app communicates with the backend to check for new versions and how assets are distributed.

## Facts
- The application assets are located in the unpacked directory: $APP/Contents/Resources/app.asar.unpacked/dist/assets
- The update check endpoint is GET /api/hermes/update/check
- Update logic is implemented in apps/desktop/electron/connection-config.ts and apps/desktop/src/api/system.ts
- The backend is considered the authority for versioning and update state
- 'Passive read' error patterns exist in electron/main.ts and host-backend-singleton.ts regarding cloud machine status

## Concepts
- Electron app structure
- API update check
- backend authority pattern
- Passive read error

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `apps/desktop/electron/connection-config.ts`
- `apps/desktop/src/api/system.ts`
- `apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
