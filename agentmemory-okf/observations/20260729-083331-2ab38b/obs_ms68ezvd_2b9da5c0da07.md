---
type: file_edit
title: Fix CSS custom property typing in profile switcher style
description: Replaced bracketed custom-property keys with a spread Record in the inline style object
resource: agentmemory://observation/obs_ms68ezvd_2b9da5c0da07
tags: ["React inline styles", "CSS custom properties", "TypeScript CSSProperties", "profile switcher", "file_edit"]
timestamp: 2026-07-29T15:20:49.174250+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

The inline style object in the profile switcher was updated to pass CSS custom properties through a typed Record spread instead of direct bracketed keys. This targets the TypeScript error about unknown properties on CSSProperties while preserving the pulse color and ring values used by the keyframes.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Replaced ['--profile-pulse-color' as const] and ['--profile-pulse-ring' as const] assignments with ...({ ['--profile-pulse-color']: hue, ['--profile-pulse-ring']: ring } as Record<string, string>)
- Patch applied successfully and modified one file
- Lint was skipped because no linter is configured for .tsx files
- LSP diagnostics reported TS2353 for the old '['--profile-pulse-color' as const]' property in CSSProperties

## Concepts
- React inline styles
- CSS custom properties
- TypeScript CSSProperties
- profile switcher

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 5 · Confidence: 1_
