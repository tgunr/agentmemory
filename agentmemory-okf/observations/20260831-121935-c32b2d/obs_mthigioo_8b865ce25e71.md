---
type: file_edit
title: Patched okf-agentmemory-index SKILL.md with Grok export schema details
description: Skill documentation update for grok_to_okf.py: added export path, schema quirks, and media recoverability audit
resource: agentmemory://observation/obs_mthigioo_8b865ce25e71
tags: ["Grok data export", "skill documentation", "schema mapping", "idempotent file generation", "media asset recovery", "file_edit"]
timestamp: 2026-08-31T17:27:06.643557+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

A skill documentation patch added detailed Grok data-export schema notes and a media audit result to the okf-agentmemory-index skill, preserving the existing grok_to_okf.py description. The update records schema traps (flat lists, _id key, None workspace links) and warns that generated media is largely unrecoverable, so text-only import is the complete one. This matters for future imports and avoids wasted cycles on missing media files.

## Facts
- Patched SKILL.md in skill 'okf-agentmemory-index' with 1 replacement via skill_manage action=patch.
- grok_to_okf.py finds prod-grok-backend.json under ttl/30d/export_data/<user_id>/ in the export zip/dir.
- Grok export top level is flat lists: {conversations, projects, tasks, media_posts} (not dicts).
- Each conversation entry nests {conversation: {...}, responses: [{response: {...}, share_link}]}; response id key is _id, not id (KeyError trap).
- Project id key is workspace_id; conversations link via conversation.workspace_id, often all None; Grok "projects" are image-tool state shells (Logo Design, Reimagine...) with zero conversation linkage and no asset references.
- media_posts fields: id, user_id, original_prompt, media_type, create_time, link; id equals asset-server UUID (prod-mc-asset-server/<uuid>/content in the zip).
- Media mostly unrecoverable per 2026-08 audit: of 89 shipped asset files only ~17 match a media_post; ~68 are orphaned with zero JSON refs; most media_posts including all 23 videos have no file in the zip. Text-only import is the complete import; extract identifiable images only if explicitly asked.
- grok_to_okf.py is idempotent with deterministic grok__<cid>.md filenames; converts Mongo {"$":{"date"}...} style times (numberLong ms); walks leaf path chain for linear thread; text only, media/audio skipped.

## Concepts
- Grok data export
- skill documentation
- schema mapping
- idempotent file generation
- media asset recovery

## Files
- `okf-agentmemory-index/SKILL.md`

_Importance: 6 · Confidence: 1_
