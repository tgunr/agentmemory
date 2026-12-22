---
type: Observation
title: Skill creation failed: description exceeds 60-char budget
description: Attempt to create hermes-sidebar-project-scoping skill in autonomous-ai-agents category
resource: agentmemory://observation/obs_msacwqaz_86c01dfdb0f4
tags: ["skill creation", "description length budget", "autonomous AI agents", "desktop sidebar project scoping", "reactive store comparison", "session cwd sync", "observation"]
timestamp: 2026-08-01T12:37:39.694819+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

An attempt to create a debugging skill about Hermes Desktop sidebar project scoping was rejected because its description was too long. The failure is a metadata validation error, not a code change, and the proposed fix remains documented in the skill body. Recreating the skill requires shortening the description to one sentence of 60 characters or fewer.

## Facts
- skill_manage action=create failed; the skill was not created
- Category: autonomous-ai-agents; skill name: hermes-sidebar-project-scoping; version 1.0.0; author Hermes Agent; license MIT
- Error: description is 63 chars, but new skills must fit a 60-char system-prompt budget requiring one sentence, trigger first, ending with a period
- Error explains the skill index truncates longer descriptions to 57 chars plus '...', destroying the routing signal; detail should move into the skill body
- Skill body documents a sidebar bug: clicking project CNC or Add new session switches the folder cwd to the Running Horses sub-project instead of staying on CNC
- Root cause in followActiveSessionCwd: it compares the resolved projectId against transient $projectScope instead of backend-synced $activeProjectId, causing a race that can call enterProject for the wrong project

## Concepts
- skill creation
- description length budget
- autonomous AI agents
- desktop sidebar project scoping
- reactive store comparison
- session cwd sync

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts`
- `apps/desktop/src/app/contrib/wiring.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `tui_gateway/project_tree.py`
- `tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
