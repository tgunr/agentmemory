---
type: CommandRun
title: Grep for avg_tps/dev_credits_spent and UsageStats references
description: Searched ui-tui and desktop SDK TypeScript files for cost/credits and stats field usage
resource: agentmemory://observation/obs_mu9i9uhg_6aa149301b0e
tags: ["grep", "avg_tps", "dev_credits_spent", "UsageStats", "TypeScript", "commandrun"]
timestamp: 2026-09-20T07:39:28.272665+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Ran a recursive grep to locate TypeScript files referencing avg_tps or dev_credits_spent in the ui-tui directory, plus a check for UsageStats fields in the desktop SDK types and lib modules. Four files were identified for the cost/credits terms, while the UsageStats search produced no results.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent with exit code 0
- avg_tps or dev_credits_spent found in ui-tui/src/components/appChrome.tsx
- avg_tps or dev_credits_spent found in ui-tui/src/gatewayTypes.ts
- avg_tps or dev_credits_spent found in ui-tui/src/__tests__/appChromeStatusRule.test.tsx
- avg_tps or dev_credits_spent found in ui-tui/src/__tests__/appChromeStatusRuleDevCredits.test.tsx
- UsageStats grep in apps/desktop/src/sdk/types.ts and apps/desktop/src/lib/*.ts returned no matches

## Concepts
- grep
- avg_tps
- dev_credits_spent
- UsageStats
- TypeScript

## Files
- `ui-tui/src/components/appChrome.tsx`
- `ui-tui/src/gatewayTypes.ts`
- `ui-tui/src/__tests__/appChromeStatusRule.test.tsx`
- `ui-tui/src/__tests__/appChromeStatusRuleDevCredits.test.tsx`
- `apps/desktop/src/sdk/types.ts`

_Importance: 4 · Confidence: 1_
