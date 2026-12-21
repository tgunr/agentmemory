---
type: CommandRun
title: Located Hermes WebUI projects.json resolution
description: Checked PROJECTS_FILE in the WebUI source and looked for an ai profile projects.json
resource: agentmemory://observation/obs_ms88kp78_2cccf89385a4
tags: ["Hermes WebUI", "PROJECTS_FILE resolution", "profile state directories", "projects.json configuration", "commandrun"]
timestamp: 2026-07-31T01:00:47.632373+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 4
confidence: 1
---
# Summary

The diagnostic investigated how the Hermes WebUI resolves its projects.json and whether an ai profile has a dedicated file. No projects.json exists for the ai profile, while /Users/davec/.hermes/webui/projects.json is present and likely the active WebUI file. No running WebUI process exposed HERMES_WEBUI_STATE_DIR to confirm an environment override.

## Facts
- No projects.json exists at /Users/davec/.hermes/profiles/ai/projects.json, so the WebUI would use a default path for the ai profile.
- An actual projects.json was found at /Users/davec/.hermes/webui/projects.json, sized 589 bytes and modified Jul 25 05:47.
- The WebUI source at /Users/davec/hermes-webui/api/models.py references PROJECTS_FILE, including existence checks and JSON read/write operations.
- No running hermes-webui/server.py process with HERMES_WEBUI_STATE_DIR was detected.

## Concepts
- Hermes WebUI
- PROJECTS_FILE resolution
- profile state directories
- projects.json configuration

## Files
- `/Users/davec/hermes-webui/api/models.py`
- `/Users/davec/.hermes/webui/projects.json`

_Importance: 4 · Confidence: 1_
