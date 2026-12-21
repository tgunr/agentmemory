---
type: Search
title: Search skills dir for eviction/landlord/tenant/rent terms
description: File-only grep across ~/.hermes/skills returned 20 files (at limit), dominated by likely false positives
resource: agentmemory://observation/obs_mu0785dr_5140b8d3bde5
tags: ["file search", "skills directory", "pattern matching false positives", "eviction", "landlord tenant", "forcible detainer", "memory pressure eviction", "search"]
timestamp: 2026-09-13T19:20:17.724364+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

A file-only search of the Hermes skills directory for eviction/landlord/tenant/rent/forcible-detainer terms returned the maximum 20 files, but the matches appear to be incidental substring or unrelated-context hits rather than a dedicated housing-law skill. The search likely needs refining (word-boundary or content-mode grep) to determine whether any real eviction/tenant-related skill exists.

## Facts
- Pattern: eviction|landlord|tenant|rent|forcible detainer
- Path: /Users/davec/.hermes/skills, output_mode files_only, limit 20
- total_count hit 20 files, matching the limit, so results may be truncated
- No obvious housing/eviction legal skill surfaced; likely matches are substring hits on "rent" (e.g., current, parent, different, transparent) and "eviction"/"tenant" in cache/memory/multi-tenant contexts
- Notable results: agentmemory-hermes-integration/SKILL.md, computer-use/SKILL.md, mlops/tq-serve-debug/references/memory-pressure-recovery.md, mlops/local-llm-benchmark/SKILL.md, aviation/faa-tfr-lookup/SKILL.md, hermes-slash-command-dispatch/SKILL.md, rare/humanizer/SKILL.md
- Many hits are media/creative references (ascii-art, songwriting-and-ai-music, ascii-video, manim-video, p5js, heartmula, visual-design, pixel-art, excalidraw, architecture-diagram, comfyui_plugin_init.py)

## Concepts
- file search
- skills directory
- pattern matching false positives
- eviction
- landlord tenant
- forcible detainer
- memory pressure eviction

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/computer-use/SKILL.md`
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/references/memory-pressure-recovery.md`
- `/Users/davec/.hermes/skills/mlops/local-llm-benchmark/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/skills/rare/humanizer/SKILL.md`
- `/Users/davec/.hermes/skills/aviation/faa-tfr-lookup/SKILL.md`

_Importance: 2 · Confidence: 1_
