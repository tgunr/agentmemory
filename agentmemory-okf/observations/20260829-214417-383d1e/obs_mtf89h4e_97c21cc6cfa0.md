---
type: CommandRun
title: Inspect AI profile disabled skills config
description: Read ~/.hermes/profiles/ai/config.yaml via Python YAML parser
resource: agentmemory://observation/obs_mtf89h4e_97c21cc6cfa0
tags: ["YAML configuration", "Hermes profiles", "disabled skills", "commandrun"]
timestamp: 2026-08-30T03:06:09.515959+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 2
confidence: 1
---
# Summary

The command loaded the AI profile YAML configuration and printed its skills.disabled list and skills keys. It confirmed 45 disabled skills and that the skills section also includes external_dirs, without exposing that value.

## Facts
- Command ran successfully with exit code 0 and no error.
- skills section keys are external_dirs and disabled.
- ai skills.disabled contains 45 entries: airtable, apple-reminders, arxiv, ascii-art, ascii-video, audiocraft-audio-generation, baoyu-infographic, blogwatcher, claude-code, claude-design, codex, design-md, diy, excalidraw, findmy, heartmula, himalaya, llm-wiki, manim-video, maps, nano-pdf, node-inspect-debugger, notion, obsidian, ocr-and-documents, opencode, openhue, p5js, petdex, polymarket, popular-web-designs, powerpoint, pretext, research-paper-writing, segment-anything-model, sketch, songsee, songwriting-and-ai-music, teams-meeting-pipeline, touchdesigner-mcp, uv-printing, vectric-cam, xurl, youtube-content, yuanbao.

## Concepts
- YAML configuration
- Hermes profiles
- disabled skills

## Files
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 2 · Confidence: 1_
