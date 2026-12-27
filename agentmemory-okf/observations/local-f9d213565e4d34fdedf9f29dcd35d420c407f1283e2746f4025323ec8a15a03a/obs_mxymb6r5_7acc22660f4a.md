---
type: CommandRun
title: Inspect Hermes desktop env-credentials settings code and i18n strings
description: Ran terminal commands to read env-credentials.tsx and search i18n/CLI files for credential handling
resource: agentmemory://observation/obs_mxymb6r5_7acc22660f4a
tags: ["React hooks", "env var credentials management", "i18n", "profile scoping", "desktop app settings UI", "commandrun"]
timestamp: 2026-12-22T11:25:50.705189+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent inspected the Hermes desktop app's credential/env-var settings implementation to understand how environment variables are listed, filtered, and edited across provider and keys pages. This matters for extending or debugging credential management and per-profile scoping. Details beyond line 140 and the grep results remain unknown because the output was truncated.

## Facts
- Read the first 140 lines of ~/.hermes/hermes-agent/apps/desktop/src/app/settings/env-credentials.tsx, a React settings page importing deleteEnvVar/getEnvVars/revealEnvVar/setEnvVar from '@/hermes', EnvVarInfo from '@/types/hermes', and queryClient/confirm/notify stores.
- The file exports filterEnv, which first gates on info.category matching the requested category, then does case-insensitive free-text matching across the key name, description, and an optional extra string.
- It exports SettingsCategoryHeading, a component rendering a category icon/title with an optional count Pill.
- It defines useEnvCredentials, owning the env-var fetch plus edit/reveal/save/delete lifecycle so Providers and Keys pages share one source of truth instead of duplicating plumbing.
- useEnvCredentials accepts an optional requestedProfile resolved via useSettingsRequestScope; undefined means the app-wide active profile, while the API treats an explicit null as targeting the primary/default backend. It keeps one token per target profile, closed when the target changes, so late replies from the previous profile cannot paint onto the new one.
- Greps checked apps/desktop/src/i18n/en.ts for 'Tools & Keys' and apiKeys, and hermes_cli/desktop_rpc*.py plus hermes_cli/*.py for env_credentials/env-credentials/custom_env/.env references; output was truncated at 5000 chars.
- The call succeeded with status ok and no error after 6367 ms, but output was cut off mid-hook-description.

## Concepts
- React hooks
- env var credentials management
- i18n
- profile scoping
- desktop app settings UI

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/env-credentials.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/hermes_cli/desktop_rpc*.py`
- `~/.hermes/hermes-agent/hermes_cli/*.py`

_Importance: 4 · Confidence: 1_
