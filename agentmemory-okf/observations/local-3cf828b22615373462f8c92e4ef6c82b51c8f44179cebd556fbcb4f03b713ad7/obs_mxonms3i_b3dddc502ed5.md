---
type: decision
title: Gold-on-Black Theme Deployment
description: Implementation of CSS overrides for brand compliance
resource: agentmemory://observation/obs_mxonms3i_b3dddc502ed5
tags: ["CSS theme overrides", "Accessibility audit compliance", "Brand tokens", "Focus-visible states", "Contrast ratio verification", "decision"]
timestamp: 2026-12-15T12:05:09.438467+00:00
source: agentmemory
session_id: local-3cf828b22615373462f8c92e4ef6c82b51c8f44179cebd556fbcb4f03b713ad7
importance: 8
confidence: 1
---
# Summary

Deployed the gold-on-black theme layer by appending scoped CSS overrides to the live index.php. The update ensures focus-visible states, hover borders, and selection colors align with brand gold, while respecting the technical limitation that CSS cannot modify opaque PNG artwork pixels.

## Facts
- Brand gold token: --accent #d4af37; Stage color: #000000
- Overrode 3 blue #6ea8ff focus-visible outlines to var(--accent) per audit §9.4.3
- CSS cannot recolour opaque PNG artwork (15 landing thumbs, 21 fallbacks, 71 inverted, 4 grey-ground) per audit §6/§9.1
- Contrast ratios verified: --accent on #000 is 9.99:1; --ink on --bg is 11.99:1
- Deployment method: Appended scoped CSS block to inline style in designs/index.php

## Concepts
- CSS theme overrides
- Accessibility audit compliance
- Brand tokens
- Focus-visible states
- Contrast ratio verification

## Files
- `/alpha/sites/cc/designs/index.php`
- `/Users/davec/.hermes/kanban/workspaces/t_b4c94563/theme-notes.md`
- `/Users/davec/.hermes/kanban/workspaces/t_b4c94563/gold-theme.patch`
- `/Users/davec/.hermes/kanban/workspaces/t_b4c94563/gold-on-black-overrides.css`

_Importance: 8 · Confidence: 1_
