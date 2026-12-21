---
type: Observation
title: Skill lookup failed for empty skill name
description: skill_view called with empty input; no skill loaded
resource: agentmemory://observation/obs_mt7axcpn_9a766f6332c2
tags: ["skill_view", "skills_list", "skill discovery", "observation"]
timestamp: 2026-08-24T13:58:33.370168+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 1
confidence: 1
---
# Summary

The agent attempted to load a skill but supplied no skill name, so the lookup failed with "Skill '' not found." The response instead enumerated the available skills and pointed to skills_list for a full inventory, indicating a skill name must be provided explicitly.

## Facts
- skill_view was invoked with an empty input object, so the requested skill name was an empty string.
- The call returned success: false with the error "Skill '' not found."
- Available skills listed: agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-notes, bettertouchtool, macos-computer-use, macos-integrations, popclip-extensions.
- The response hint advised using skills_list to see all available skills.

## Concepts
- skill_view
- skills_list
- skill discovery

_Importance: 1 · Confidence: 1_
