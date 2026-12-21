---
type: Search
title: Profile and active session identifier search across codebase
description: Searched for HERMES_PROFILE, CURRENT_SESSION, active session, profile_name, quick_commands in hermes-agent
resource: agentmemory://observation/obs_mtbzs8ia_a5f8ed93fa82
tags: ["profile resolution", "active session management", "environment variable configuration", "Python", "search"]
timestamp: 2026-08-27T20:45:29.725795+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

A file search returned 40 matches across seven files for profile-name and active-session-related identifiers. The codebase resolves the current profile primarily through HERMES_PROFILE_NAME/HERMES_PROFILE environment variables, with a fallback to the CLI profile manager and a "default" fallback. The CLI also manages claiming and releasing active session slots during startup and shutdown, logging failures at debug/warning levels.

## Facts
- 40 total matches found across 7 files matching *.py, *.ts, *.js, *.sh, *.yaml, *.yml
- lifecycle_guard.py _current_profile_name() prefers HERMES_PROFILE_NAME / HERMES_PROFILE env vars, falls back to hermes_cli.profiles.get_active_profile_name()
- plugin_api.py _active_profile_name() defaults to "default" when no active profile found
- cli.py logs warnings when failing to claim or release active session slot
- cron/scheduler.py iterates list_profile_names() to create bot chat entries per profile
- gateway/status.py _profile_name_for_home() maps profile home directories to profile names

## Concepts
- profile resolution
- active session management
- environment variable configuration
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/optional-skills/migration/openclaw-migration/scripts/openclaw_to_hermes.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`
- `/Users/davec/.hermes/hermes-agent/web/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
