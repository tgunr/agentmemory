---
type: Search
title: Search codebase for profile move command references
description: Grep across hermes-agent Python, JS, TS, TSX, and HTML files for move-to-profile identifiers
resource: agentmemory://observation/obs_mvul8py6_ad04cd15199a
tags: ["profile move feature", "session actions menu", "i18n translation keys", "TUI gateway tests", "grep codebase search", "search"]
timestamp: 2026-10-30T06:25:26.619095+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A grep search was run to locate profile-move implementations and UI references in the hermes-agent repository. Hits span TUI gateway tests, desktop app source and compiled bundles, and i18n files, indicating the feature is implemented across multiple layers. This helps map where the profile move action is wired and localized.

## Facts
- Search used grep -rn for patterns "Move to [Pp]rofile", moveToProfile, and move_to_profile with --include filters for *.py, *.js, *.ts, *.tsx, *.html, limited to 30 file paths via head -30.
- Matches included tests/tui_gateway/test_session_profile_move.py, indicating a test suite for session profile moves in the TUI gateway.
- Desktop app assets actions-BqW5qcS3.js and main-Dz-UeppY.js, plus their mac-arm64 release copies under app.asar.unpacked/dist/assets, also matched, showing compiled/action code references.
- Source matches included apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx plus test files session-actions-menu.test.tsx, session-row-rename-drag.test.tsx, and session-row-actions.test.tsx.
- i18n keys found in apps/desktop/src/i18n/en_projects.ts and types_projects.ts, suggesting localized UI strings for the profile move action.
- Command exited with code 0 and produced no error output.

## Concepts
- profile move feature
- session actions menu
- i18n translation keys
- TUI gateway tests
- grep codebase search

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_session_profile_move.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/actions-BqW5qcS3.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/main-Dz-UeppY.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/actions-BqW5qcS3.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/main-Dz-UeppY.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-row-rename-drag.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-row-actions.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts`

_Importance: 2 · Confidence: 1_
