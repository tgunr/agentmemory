---
type: CommandRun
title: Inspect keys settings component and i18n keys
description: execute_code ran sed and grep on desktop app files
resource: agentmemory://observation/obs_mxymcke4_3e55a449cb6c
tags: ["React TypeScript settings component", "env var name validation", "i18n localization keys", "commandrun"]
timestamp: 2026-12-22T11:26:55.036969+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

A code execution tool inspected the desktop app's keys settings component and English i18n file to understand how settings keys are categorized and localized. The keys-settings.tsx file defines view categories (custom, settings, tools), validates env var names against a regex mirroring the backend guard, and renders a form for adding custom keys. The output was truncated after showing the first command's content.

## Facts
- Ran sed -n '40,300p' on ~/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx
- Ran grep -n 'keys:' -A 60 on ~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- VIEW_CATEGORIES maps KeysView to categories: custom=['custom'], settings=['setting','messaging'], tools=['tool']
- ENV_VAR_NAME_RE = /^[A-Za-z_][A-Za-z0-9_]*$/ validates env var names client-side
- CustomKeyAddForm component renders a row to add arbitrary custom env keys with conflict and invalid-name feedback
- execute_code completed successfully in 4913ms; output truncated at approximately 9000 characters

## Concepts
- React TypeScript settings component
- env var name validation
- i18n localization keys

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
