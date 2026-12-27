---
type: Search
title: Searched portal sidebar for folder and primary actions
description: Terminal grep in ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/portal
resource: agentmemory://observation/obs_mxyhflyp_2187917d2ce7
tags: ["React sidebar", "folder management", "terminal grep", "search"]
timestamp: 2026-12-22T09:09:18.961522+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

The search surveyed the portal sidebar code for folder-management and primary-state references. It found relevant UI labels in project dialog and agent project components, but no setPrimary usage in the sampled non-test files.

## Facts
- Command listed the portal directory contents and searched non-test TSX files for removeFolder, addFolder, setPrimary, and primary.
- removeFolder appears in ./portal-create-project-dialog.tsx at line 225 as an aria-label.
- addFolder and attachFolder appear in ./portal-agent-projects.tsx at line 186.
- No setPrimary matches were shown in the grep results.
- primary matches include ./portal-type-label.tsx and ./usage-stats-card.tsx.

## Concepts
- React sidebar
- folder management
- terminal grep

## Files
- `portal-create-project-dialog.tsx`
- `portal-agent-projects.tsx`
- `portal-type-label.tsx`
- `usage-stats-card.tsx`

_Importance: 2 · Confidence: 1_
