---
type: CommandRun
title: Searched Hermes desktop source for API keys and Tools & Keys navigation
description: Grep-based discovery of settings layout in ~/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_mxymawcy_8c212ce5c1e5
tags: ["API keys management UI", "settings navigation", "sidebar subnav / sub-views", "environment variable key mapping", "i18n labels (t.settings.nav.apiKeys)", "React TypeScript desktop app", "commandrun"]
timestamp: 2026-12-22T11:25:37.234019+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent ran grep-based searches through the Hermes desktop app source to map how the "Tools & Keys" page and API key settings are structured, navigated, and labeled, including command palette entries, sidebar sub-navigation, and environment-variable-based key display. This codebase reconnaissance was likely preparation for a related UI or settings change. The second and third grep targets (env-var variants and YouTube i18n strings) had truncated output.

## Facts
- Searched apps/desktop/src for "Tools & Keys|apiKeys" excluding i18n and tests; results showed the API keys surface tied to t.settings.nav.apiKeys labels in command-palette/index.tsx (lines ~1422, ~1532), settings/index.tsx (line ~676), model-settings-unified.tsx (line ~206), and keys-settings.tsx (line ~239).
- keys-settings.tsx:30 comment states sub-views are surfaced as sidebar subnav under Tools & Keys; settings/index.tsx places them as sidebar subnav under the Tools & Keys page.
- toolset-config-panel.tsx defines apiKeysTarget(key, owner) and openInKeys which navigates to the API key target for an env var (lines ~75, ~182).
- providers-settings.tsx shows apiKeysShown when view === 'keys' or (oauthProviders.length === 0 and no OWN_PANE_VIEW[view]); keyGroupByEnv maps keys to env vars (lines ~903, ~914).
- redesign-navigation.ts:166 comment says Providers and Tools & Keys have in-page tabs owning their sub-views, so the route is the parent; redesign-navigation.test.ts:187 asserts Providers and Tools & Keys remain top-level pages with no breadcrumb.
- settings scope comment (settings-scope.ts:7, profile-scope.tsx:324) lists top-level pages: Safety, Memory & Context, Voice, Tools & Keys, plus Custom and Messaging overlay.
- Also ran greps for env-vars/envVars/API-keys/api-keys and for "youtube" in i18n en*.ts; that part of output was truncated.

## Concepts
- API keys management UI
- settings navigation
- sidebar subnav / sub-views
- environment variable key mapping
- i18n labels (t.settings.nav.apiKeys)
- React TypeScript desktop app

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/index.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/providers-settings.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/toolset-config-panel.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/command-palette/index.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/redesign-navigation.ts`

_Importance: 5 · Confidence: 1_
