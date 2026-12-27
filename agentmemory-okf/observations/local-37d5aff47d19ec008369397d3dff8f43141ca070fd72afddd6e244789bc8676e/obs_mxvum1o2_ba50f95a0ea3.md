---
type: Search
title: Grep search for async patterns and browser extension references
description: Searched Hermes agent codebase for "without waiting" and "browser extension" across TS, TSX, JSON, and MD files
resource: agentmemory://observation/obs_mxvum1o2_ba50f95a0ea3
tags: ["async patterns", "browser extension", "non-blocking operations", "hermes-browser-extension", "WXT", "search"]
timestamp: 2026-12-20T12:54:55.728102+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the ~/.hermes/hermes-agent directory for references to asynchronous execution patterns ("without waiting") and browser extension development. The search surfaced multiple code locations implementing non-blocking behavior across the UI, CLI, and web frontend, plus documentation for the hermes-browser-extension plugin and page-agent browser extension built with WXT and React.

## Facts
- Found async/non-waiting patterns in ui-tui display.ts (5s mtime poll) and useVirtualHistory.ts (scroll/input event)
- Found browser extension references in page-agent SKILL.md (WXT + React, dev:ext script) and photon README.md
- Found --no-wait CLI flag in inference-sh-cli cli-reference.md and running-apps.md section
- Found hermes-browser-extension catalog entry in scripts/ci/catalog_core_imports/h.json with SHA 438460d460e67855d1183f6fc7a149292f3f722f
- Found async pattern in web/src/pages/SessionsPage.tsx (page navigation)
- Search excluded node_modules, .build, .kilo directories and limited to head -20 results

## Concepts
- async patterns
- browser extension
- non-blocking operations
- hermes-browser-extension
- WXT

## Files
- `./ui-tui/src/app/slash/commands/display.ts`
- `./ui-tui/src/hooks/useVirtualHistory.ts`
- `./plugins/platforms/photon/README.md`
- `./optional-skills/web-development/page-agent/SKILL.md`
- `./optional-skills/devops/inference-sh-cli/references/cli-reference.md`
- `./optional-skills/devops/inference-sh-cli/references/running-apps.md`
- `./web/src/pages/SessionsPage.tsx`
- `./scripts/ci/catalog_core_imports/h.json`

_Importance: 5 · Confidence: 1_
