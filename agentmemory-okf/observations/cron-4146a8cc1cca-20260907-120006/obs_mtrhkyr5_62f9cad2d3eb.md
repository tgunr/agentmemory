---
type: Error
title: skill_view failed: skill 'himalaya' not found
description: post_tool_call hook requesting unavailable skill
resource: agentmemory://observation/obs_mtrhkyr5_62f9cad2d3eb
tags: ["skill discovery", "skill_view", "skill catalog", "error"]
timestamp: 2026-09-07T17:00:16.239490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The skill_view tool was called for a non-existent skill named "himalaya". The system rejected the request and returned a catalog of 20 available skills plus a hint to use skills_list for discovery. This is a routine failed lookup with no state change.

## Facts
- skill_view invoked with name "himalaya" via post_tool_call hook
- Response: success=false, error="Skill 'himalaya' not found."
- 20 available skills listed, including agents-sdk, cloudflare, computer-use, durable-objects, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, apple-mail, apple-notes, bettertouchtool
- Hint advises using skills_list to see all available skills

## Concepts
- skill discovery
- skill_view
- skill catalog

_Importance: 2 · Confidence: 1_
