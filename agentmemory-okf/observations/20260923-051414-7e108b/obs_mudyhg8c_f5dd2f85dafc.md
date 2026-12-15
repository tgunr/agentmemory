---
type: Error
title: Skill patch rejected: skill not curator-managed
description: Attempted to patch research/provider-catalogs via skill_manage
resource: agentmemory://observation/obs_mudyhg8c_f5dd2f85dafc
tags: ["skill curation", "llms.txt", "OpenRouter auto-beta-router", "dynamic pricing (-1)", "error"]
timestamp: 2026-09-23T10:24:21.606612+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

An attempt to update the research skill documentation failed because the skill belongs to the user rather than the curator. The update contained critical intelligence about fetching documentation via `llms.txt` and handling OpenRouter router settings.

## Facts
- The user attempted to update the `research/provider-catalogs` skill with technical documentation regarding `llms.txt` scraping, OpenRouter `.md` suffixes, and pricing/routing logic.
- The `skill_manage` tool rejected the patch because the skill is not curator-managed (created_by=None).
- To enable autonomous curation for this skill, the command `hermes curator adopt research/provider-catalogs` must be executed.

## Concepts
- skill curation
- llms.txt
- OpenRouter auto-beta-router
- dynamic pricing (-1)

## Files
- `research/provider-catalogs`

_Importance: 5 · Confidence: 1_
