---
type: CommandRun
title: Desktop app lint fails with 3 errors, 18 warnings
description: Ran npm run lint in desktop app; eslint reported fixable import-order and hook dependency issues
resource: agentmemory://observation/obs_mrxfmzqv_116aa3474090
tags: ["ESLint lint failure", "perfectionist/sort-imports", "React hooks exhaustive-deps", "npm workspace scripts", "Electron desktop app", "commandrun"]
timestamp: 2026-07-23T11:33:03.986905+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

The desktop Electron app's lint step fails on the hermes@0.17.0 workspace with 3 errors and 18 warnings. Errors are import-ordering violations (perfectionist/sort-imports) in src/store/profile.ts, and remaining warnings are React hook exhaustive-deps; most are auto-fixable with eslint --fix.

## Facts
- Command: cd /Users/davec/.hermes/hermes-agent/apps/desktop && npm run lint (eslint src/ electron/)
- Result: 21 problems (3 errors, 18 warnings); 3 errors and 17 warnings potentially fixable with --fix
- Error in src/store/profile.ts line 16:1 — Expected "@/store/projects" to come before "@/store/session" (perfectionist/sort-imports)
- Warning at line 412:5 — React Hook useCallback missing dependency 'setConfig' (react-hooks/exhaustive-deps)
- npm lifecycle script lint failed with code 1; workspace hermes@0.17.0, path /Users/davec/.hermes/hermes-agent/apps/desktop
- Output was truncated to last 15 lines via tail -15

## Concepts
- ESLint lint failure
- perfectionist/sort-imports
- React hooks exhaustive-deps
- npm workspace scripts
- Electron desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 4 · Confidence: 1_
