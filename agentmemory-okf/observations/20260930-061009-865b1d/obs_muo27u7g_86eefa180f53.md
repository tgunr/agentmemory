---
type: CommandRun
title: Inspect gateway exports, goToProject, and Vitest config
description: Desktop app source grep and Vitest configuration inspection
resource: agentmemory://observation/obs_muo27u7g_86eefa180f53
tags: ["TypeScript exports", "gateway lifecycle", "project navigation", "Vitest jsdom and node environments", "test setup configuration", "commandrun"]
timestamp: 2026-09-30T12:06:33.386488+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

Inspected the desktop app to map exported gateway APIs and project navigation behavior, along with Vitest environment settings. This is useful before modifying gateway activation or the goToProject/new-session flow and its test coverage.

## Facts
- src/store/gateway.ts exports SpawnPriority at line 49 and $gateway at line 326.
- gateway.ts exports activeGatewayProfileKey (337), configureGatewayRegistry (341), setPrimaryGateway (384), dialedGatewayModeFor (438), activeGatewayConnectionId (611), and requestGatewayForProfile (1288).
- gateway.ts also exports requestGatewayForAgent (1337), ensureGatewayForAgent (1902), ensureGatewayForProfile (1988), ensureActiveGatewayOpen (2063), and SECONDARY_MIN_LIFETIME_MS (2111).
- src/store/projects.ts exports goToProject(id: string, options?: { newSession?: boolean }) at line 121.
- goToProject calls setSidebarAgentsGrouped(true), then enterProject(id); when options.newSession is true it finds projectRootCwd for the project id and calls requestStartWorkSession(cwd, undefined, { openTab: true }), otherwise requestFreshSession().
- vitest.config.ts sets environment: 'jsdom', css.include [/status-stack\.css$/], setupFiles ['./vitest.setup.ts'], and include ['src/**/*.test.{ts,tsx}'].
- A second Vitest environment block uses environment: 'node' and includes ['electron/**/*.test.ts', 'scripts/**.test.{ts,mjs}', 'e2e/**/*.unit.test.ts'].

## Concepts
- TypeScript exports
- gateway lifecycle
- project navigation
- Vitest jsdom and node environments
- test setup configuration

## Files
- `src/store/gateway.ts`
- `src/store/projects.ts`
- `vitest.config.ts`

_Importance: 2 · Confidence: 1_
