---
type: Error
title: Memory add failed: character limit exceeded
description: Adding 3D printing entry (192 chars) would exceed 1,375-char user memory cap
resource: agentmemory://observation/obs_mtae0k7w_76a4513b8e65
tags: ["memory consolidation", "3D printing", "PrusaSlicer", "OpenSCAD printable", "STL to parametric", "error"]
timestamp: 2026-08-26T17:48:20.442431+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

The memory add action was rejected because the user memory store is near its 1,375-char cap. The attempted entry captures the user's 3D printing workflow (PrusaSlicer, STL parts, epoxy/resin molds) and the openscad-printable skill. To proceed, overlapping entries (especially the SillyTavern/roleplay/FAL and Mac/MCP/slash-command entries) must be merged or trimmed, then the add retried in the same turn.

## Facts
- Memory usage: 1,261/1,375 chars; new entry 192 chars would push to 1,453
- Failed entry content: user does 3D printing (PrusaSlicer), designs/modifies printable parts from STL, works with epoxy molds/resin over prints; relevant skill openscad-printable for STL→parametric part work
- Current entries: (1) class-level/umbrella skill naming preference; (2) NSFW/literary AI roleplay via SillyTavern+Ollama (profile 'jo'), FAL image_generate over ComfyUI SD 1.5 for anatomy prompts, reference photos at /Volumes/alpha/private/AI/; (3) Mac+Linux/pve.local, MCP router, clean GitHub installs, slash command dispatch bugs are the real bug; (4) user davec (davec@mac.com), macOS, Abacus project at /Volumes/AI/Abacus, heavy Hermes slash command use
- Entries 2 and 3 overlap heavily; consolidation via replace/remove required before retrying add

## Concepts
- memory consolidation
- 3D printing
- PrusaSlicer
- OpenSCAD printable
- STL to parametric

_Importance: 5 · Confidence: 1_
