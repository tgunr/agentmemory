---
type: Search
title: Search for matchMedia usage
description: Locating window.matchMedia references across desktop source
resource: agentmemory://observation/obs_muo7tbkt_7a1e2132af61
tags: ["matchMedia", "prefers-reduced-motion", "prefers-color-scheme", "window mocking", "media queries", "search"]
timestamp: 2026-09-30T14:43:13.754164+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Searched the desktop source directory for 'matchMedia' to identify how media queries are handled. The results show widespread use for accessibility (reduced motion) and responsive design (resolution), along with corresponding test mocks.

## Facts
- Multiple files use matchMedia to check for '(prefers-reduced-motion: reduce)'
- Usage patterns include optional chaining 'window.matchMedia?' and 'typeof window' guards
- Several test files mock or stub matchMedia using vi.stubGlobal or Object.defineProperty
- Queries detected include 'prefers-reduced-motion', 'prefers-color-scheme', and 'resolution'

## Concepts
- matchMedia
- prefers-reduced-motion
- prefers-color-scheme
- window mocking
- media queries

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/onboarding/glyph.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/onboarding/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/review.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/preview-act/act-in-page.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/preview-act/act-in-page.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/preview-act/watch-in-page.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/pet/pet-sprite.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/pet/pet-star-shower.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/particles/particle-field.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/radio/plugin.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/status-pulse.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/status-pulse.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/decode-text.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/pane-shell/tree/store.ts`

_Importance: 3 · Confidence: 1_
