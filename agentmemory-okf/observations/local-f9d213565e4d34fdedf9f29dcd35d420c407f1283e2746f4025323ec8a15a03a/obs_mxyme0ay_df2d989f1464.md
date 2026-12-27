---
type: CommandRun
title: Searched environment variable handling across Hermes codebase
description: Post-tool-call grep exploration of Python CLI and TypeScript desktop app
resource: agentmemory://observation/obs_mxyme0ay_df2d989f1464
tags: ["environment variable handling", "setEnvVar", "REST API /api/env", "CLI config management", "commandrun"]
timestamp: 2026-12-22T11:28:02.314389+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An execute_code tool ran multiple grep commands to map how environment variables are saved, validated, and exposed via API in the Hermes agent. It confirmed the Python CLI has dedicated save functions with name validation, the desktop frontend calls setEnvVar from several settings/onboarding components, and the backend exposes GET/PUT/DELETE /api/env endpoints. This establishes the full stack pattern for env var persistence.

## Facts
- Python CLI config.py defines _ENV_VAR_NAME_RE at line 87, save_env_value at line 2366, and save_env_value_secure at line 2449
- Desktop TypeScript uses setEnvVar in onboarding/store/onboarding.ts line 1668, app/settings/env-credentials.tsx lines 179 and 212, app/settings/plugin-settings.tsx line 449, and app/settings/toolset-config-panel.tsx line 17
- FastAPI routes for /api/env are in web_routers/config_env.py: GET at line 339, PUT at line 408, DELETE at line 1309
- All four grep commands completed successfully with no errors (duration 4977ms)

## Concepts
- environment variable handling
- setEnvVar
- REST API /api/env
- CLI config management

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py`
- `~/.hermes/hermes-agent/apps/desktop/src/store/onboarding.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/env-credentials.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/plugin-settings.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/toolset-config-panel.tsx`

_Importance: 5 · Confidence: 1_
