---
type: Error
title: Skill lookup failure: himalaya
description: Attempted to access non-existent skill 'himalaya'
resource: agentmemory://observation/obs_mtp0ns7q_6370cc8d89d3
tags: ["skill discovery", "skill registry", "error"]
timestamp: 2026-09-05T23:31:01.908369+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_183054
importance: 2
confidence: 1
---
# Summary

The user or system attempted to invoke a skill named 'himalaya' via skill_view, which failed because the skill is not registered. This provides a list of valid available skills for future reference.

## Facts
- The skill 'himalaya' does not exist in the current environment.
- Available skills include agents-sdk, cloudflare, durable-objects, and apple-mail among others.
- The tool suggested using 'skills_list' to view the full registry.

## Concepts
- skill discovery
- skill registry

_Importance: 2 · Confidence: 1_
