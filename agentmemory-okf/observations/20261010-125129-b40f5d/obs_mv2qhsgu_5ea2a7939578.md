---
type: Search
title: Probed Hermes desktop bundle for project/profile switcher identifiers
description: Inspected compiled mac-arm64 bundle and source refs for project UI hooks
resource: agentmemory://observation/obs_mv2qhsgu_5ea2a7939578
tags: ["desktop app bundle analysis", "asar unpacked assets", "project switcher", "profile switcher", "leveldb storage", "UI identifier probing", "search"]
timestamp: 2026-10-10T18:34:54.939271+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A terminal probe searched the compiled mac-arm64 desktop bundle and source tree to locate project/profile switcher identifiers. It revealed the built app lacks toggleProjects and Statusbar* symbols but does expose toggleWorkspace and profile-switcher, while related logic lives in the sidebar and project-scope store source. This helps distinguish compiled behavior from source-level wiring for UI tracing.

## Facts
- Built bundle index-C4VYjzSi.js does not contain the string 'toggleProjects' (index -1)
- Same bundle contains 'toggleWorkspace' at offset 3016582 and 'profile-switcher' at offset 2984115
- 'SessionContextRail', 'project-switcher', 'StatusbarProfileSwitcher', and 'StatusbarProject' are absent from the built bundle
- Source grep found config-subpages.ts:34 with id: 'projects'
- src/app/chat/sidebar/index.tsx:1041-1042 and :1257 contain comments describing the project switcher (grouped, single-profile view; ALL_PROJECTS shows projects only when a switcher exists)
- src/app/store/project-scope.ts:4 documents that the sidebar grouped view is a project switcher
- Leveldb files in ~/Library/Application Support/Hermes/Local Storage/leveldb: 029866.log, 029868.ldb, 012640.ldb, 012641.ldb

## Concepts
- desktop app bundle analysis
- asar unpacked assets
- project switcher
- profile switcher
- leveldb storage
- UI identifier probing

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-C4VYjzSi.js`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/config-subpages.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/store/project-scope.ts`

_Importance: 4 · Confidence: 1_
