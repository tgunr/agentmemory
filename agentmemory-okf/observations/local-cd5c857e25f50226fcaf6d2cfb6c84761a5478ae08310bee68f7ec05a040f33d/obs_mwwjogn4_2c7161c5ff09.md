---
type: CommandRun
title: Inspect test scripts and Vitest configuration
description: Searching package.json and Vitest configs for test setup details
resource: agentmemory://observation/obs_mwwjogn4_2c7161c5ff09
tags: ["Vitest configuration", "Playwright E2E testing", "npm scripts", "test setup files", "commandrun"]
timestamp: 2026-11-25T19:56:56.512179+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The command was executed to identify available test commands in package.json and locate Vitest configuration settings. This provides a roadmap for running desktop, UI, and E2E tests within the repository.

## Facts
- package.json contains various test scripts including 'test:desktop' (node scripts/test-desktop.mjs), 'test:ui' (vitest run --project ui), and 'test:e2e' (playwright).
- Vitest configuration uses './vitest.setup.ts' as a setupFile.
- E2E tests use Playwright with environment variables for headless execution (WLR_BACKENDS=headless).

## Concepts
- Vitest configuration
- Playwright E2E testing
- npm scripts
- test setup files

## Files
- `package.json`
- `vitest.config.*`
- `vitest.setup.ts`

_Importance: 3 · Confidence: 1_
