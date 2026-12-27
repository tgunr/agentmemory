---
type: file_edit
title: Updated AI image generation guidance in carltoncrafted-website skill
description: skill_manage patch operation on carltoncrafted-website
resource: agentmemory://observation/obs_mxm1r6wz_dd558dda3e92
tags: ["AI image generation", "prompt engineering", "skill management", "dangling reference", "file_edit"]
timestamp: 2026-12-13T16:17:11.363399+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

The carltoncrafted-website skill was patched to expand AI image generation guidance for handling garbled lettering on signs. The update distinguishes between cases where lettering is unwanted versus where it is the focal point, and references an external recipe document that does not yet exist, producing a dangling-reference lint warning.

## Facts
- skill_manage tool patched the carltoncrafted-website skill with one operation
- Updated bullet point about AI image generation garbling lettering on signs ("RUTIK", "PORCCH")
- Added conditional prompting: use "absolutely no text..." when lettering not needed; use "The only readable text in the image is exactly '…'" when lettering is the point, expecting 1-3 rolls
- Added reference to media-tools → references/ai-product-images.md for full recipe
- Lint warning: dangling-reference — references/ai-product-images.md does not exist in skill directory
- Tool call succeeded with operations_applied: 1

## Concepts
- AI image generation
- prompt engineering
- skill management
- dangling reference

## Files
- `carltoncrafted-website`

_Importance: 5 · Confidence: 1_
