---
type: Search
title: Codebase search for optimize/classify/route pattern
description: Searched desktop app TS/TSX/JS/JSX/PY files for routing and optimization references
resource: agentmemory://observation/obs_mt4i5qh6_4a48a7f6911b
tags: ["gateway routing", "batched route fallback", "route optimization", "i18n translation", "E2E regression testing", "search"]
timestamp: 2026-08-22T14:57:43.238422+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A file search across the desktop app codebase for the pattern "optimize|classify|route" returned 60 matches. Results show routing logic concentrated in test files covering session/profile/model reads, batched route fallback behavior, gateway capability switching, and TTS synthesis routing, plus optimization references in Vite config and Japanese/Traditional Chinese i18n strings. E2E specs also reference route-token drift and warm-route resume regression coverage.

## Facts
- Search pattern: optimize|classify|route across /Users/davec/.hermes/hermes-agent/apps/desktop
- Total matches: 60 across multiple file types
- Routing matches span hermes.test.ts, hermes-capability-scope.test.ts, gateway-connecting-overlay.test.tsx, floating-pet.tsx
- Route logic covers session/profile/model reads, batched route fallback on 404, gateway switch re-probing, TTS synthesis routing
- Optimization references in vite.config.ts (optimizeDeps) and i18n/ja.ts, i18n/zh-hant.ts (optimizeStreamingLatency translations)
- E2E tests cover route-token churn (#69578), warm-route resume re-render, unread dot route restore
- Openrouter appears as a gateway/provider key in i18n and onboarding components

## Concepts
- gateway routing
- batched route fallback
- route optimization
- i18n translation
- E2E regression testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/hermes.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/vite.config.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/ja.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/zh-hant.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/hermes-capability-scope.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/pet/floating-pet.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/e2e/submit-drift.spec.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/e2e/warm-resume-jitter.spec.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/e2e/unread-dot-restart.spec.ts`

_Importance: 5 · Confidence: 1_
