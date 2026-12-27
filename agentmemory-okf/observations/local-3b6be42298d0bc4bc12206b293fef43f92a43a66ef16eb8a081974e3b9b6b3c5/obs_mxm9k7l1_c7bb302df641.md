---
type: Search
title: Located probeMachineVersion references across desktop app source
description: grep search for machine-versions store usage in src/
resource: agentmemory://observation/obs_mxm9k7l1_c7bb302df641
tags: ["machine version probing", "machine-versions store", "grep code search", "search"]
timestamp: 2026-12-13T19:55:42.565173+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A grep search mapped all usages of probeMachineVersion and the machine-versions store across the desktop application. The function lives in src/store/machine-versions.ts and is consumed by settings UI components, the portal update row, and several update-related store modules, identifying it as a central machine version probing mechanism.

## Facts
- Command searched for "probeMachineVersion" or "machine-versions" in src/ with .ts/.tsx files, excluding test files
- probeMachineVersion is defined in src/store/machine-versions.ts at line 113
- probeMachineVersion is called internally at src/store/machine-versions.ts line 185 via a probe() closure
- Imported by src/app/settings/machine-version.tsx (line 23), machine-version-rows.tsx (line 14), and connection-row.tsx (line 24)
- Imported by src/app/redesign/portal-update-row.tsx (line 7), src/store/update-signal.ts (line 16), src/store/updates.ts (line 53), and src/store/updates-everything-fanout.ts (line 22)
- Command completed successfully with exit code 0 in 875ms

## Concepts
- machine version probing
- machine-versions store
- grep code search

## Files
- `src/store/machine-versions.ts`
- `src/app/settings/machine-version.tsx`
- `src/app/settings/machine-version-rows.tsx`
- `src/app/settings/connection-row.tsx`
- `src/app/redesign/portal-update-row.tsx`
- `src/store/update-signal.ts`
- `src/store/updates.ts`
- `src/store/updates-everything-fanout.ts`

_Importance: 4 · Confidence: 1_
