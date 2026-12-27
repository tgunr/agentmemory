---
type: CommandRun
title: skill_manage patches media-tools skill with 3 edits
description: post_tool_call hook observed successful skill_manage invocation
resource: agentmemory://observation/obs_mxm1r4hm_032dbdaafdd4
tags: ["skill_manage", "media-tools skill", "skill patching", "AI product images", "commandrun"]
timestamp: 2026-12-13T16:17:08.218751+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied three successful patch operations to the media-tools skill. It shortened the skill description, added a "When to Use" section referencing AI product images, and added a table row mapping product/mockup image generation to the ai-product-images sub-skill. This updates skill documentation and routing for media generation capabilities.

## Facts
- Tool: skill_manage, status: ok, duration: 61ms
- Skill name: media-tools
- Operation 1: Patched description to "Media tools: GIF search, music, Manim, art, AI images"
- Operation 2: Added "## When to Use" section and AI Product & Mockup Images section intro before GIF Search section
- Operation 3: Added table row mapping "Generate a product/mockup image" to "ai-product-images"
- All 3 operations applied successfully, results show success: true
- Task ID: 10bcee23-e6f6-4331-a915-80cf1c4a7e6a

## Concepts
- skill_manage
- media-tools skill
- skill patching
- AI product images

## Files
- `media-tools`

_Importance: 5 · Confidence: 1_
