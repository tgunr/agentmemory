---
type: Error
title: Skill lookup failure: google-workspace
description: Attempted to access non-existent google-workspace skill
resource: agentmemory://observation/obs_mt74l7hm_3791c24feae8
tags: ["skill management", "available skills", "error"]
timestamp: 2026-08-24T11:01:09.031770+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_060009
importance: 2
confidence: 1
---
# Summary

The agent attempted to use the 'google-workspace' skill but encountered a failure because the skill is not present in the list of available skills. This prevents any intended Google Workspace integrations from proceeding.

## Facts
- The skill 'google-workspace' is not installed or available in the current environment.
- Available skills include: agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode, session-discipline, apple-notes, bettertouchtool, macos-computer-use, macos-integrations, popclip-extensions.
- System suggested using skills_list for further discovery.

## Concepts
- skill management
- available skills

_Importance: 2 · Confidence: 1_
