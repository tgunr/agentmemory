---
type: CommandRun
title: Searched desktop settings for Workspace and repo_scan_roots
description: Terminal grep in app/settings for workspace and repo scan root references
resource: agentmemory://observation/obs_mxyhjjy1_6e7a42f8b6a2
tags: ["repository scan roots", "workspace configuration", "desktop settings UI", "session store workspace default", "TypeScript settings modules", "commandrun"]
timestamp: 2026-12-22T09:12:22.969083+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A terminal grep across desktop settings files located the Workspace setting label and its desktop.repo_scan_roots config key in constants.ts, along with workspace initialization helpers in sessions-settings.tsx. This identifies where repository scan roots and workspace defaults are referenced in the desktop settings UI and store integration. The command completed successfully with exit code 0.

## Facts
- Ran grep -rn "repo_scan_roots\|Workspace" in app/settings/*.ts and app/settings/*.tsx, excluding tests, limited to 30 results, from /Users/davec/.hermes/hermes-agent/apps/desktop/src.
- Returned five matching lines with exit code 0 and no error.
- app/settings/constants.ts line 814 contains label: 'Workspace', and line 819 contains 'desktop.repo_scan_roots'.
- app/settings/profile-scope.tsx line 324 has a comment grouping settings including Model, Workspace, Safety, Memory and Context, Voice, Tools and Keys, and Custom.
- app/settings/sessions-settings.tsx line 22 imports $connection, applyConfiguredDefaultProjectDir, and ensureDefaultWorkspaceCwd from '@/store/session', and line 496 calls ensureDefaultWorkspaceCwd().

## Concepts
- repository scan roots
- workspace configuration
- desktop settings UI
- session store workspace default
- TypeScript settings modules

## Files
- `app/settings/constants.ts`
- `app/settings/profile-scope.tsx`
- `app/settings/sessions-settings.tsx`

_Importance: 2 · Confidence: 1_
