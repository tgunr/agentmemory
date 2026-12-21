---
type: Search
title: Searched ProfileGlyph component in profile-glyph.tsx
description: Search for ProfileGlyph, icon, and color matches in the desktop UI component file
resource: agentmemory://observation/obs_mun4cuks_714f3b9e1ca7
tags: ["ProfileGlyph", "Codicon home icon", "profile color soft tint", "React JSX component", "desktop UI", "search"]
timestamp: 2026-09-29T20:18:40.200894+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A search of profile-glyph.tsx surfaced ProfileGlyph, a presentational component that centralizes profile marks in the desktop UI. The default profile uses a home Codicon while other profiles use a soft color tint with their initial.

## Facts
- search_files returned 30 matches for pattern export function ProfileGlyph|icon|color with context 2 in /Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/profile-glyph.tsx.
- The file imports profileColorSoft from @/lib/profile-color, profileShortLabel from @/lib/profile-short-label, cn from @/lib/utils, and Codicon from ./codicon.
- ProfileGlyph is exported and accepts className, color, isDefault, name, and rest props; color is null or string, isDefault is boolean, and name is string.
- The default profile branch renders a Codicon named home with size 0.75rem and class text-(--ui-text-quaternary) inside a span with cn grid size-4 shrink-0 place-items-center.
- The non-default branch applies backgroundColor profileColorSoft(color ?? var(--ui-text-quaternary), 22) and color color ?? undefined, consistent with a soft tint carrying the profile initial.
- The component comment states the default profile has no color of its own and an initial would read as just another named profile; callers resolve color from $profileColors.

## Concepts
- ProfileGlyph
- Codicon home icon
- profile color soft tint
- React JSX component
- desktop UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/components/ui/profile-glyph.tsx`

_Importance: 3 · Confidence: 1_
