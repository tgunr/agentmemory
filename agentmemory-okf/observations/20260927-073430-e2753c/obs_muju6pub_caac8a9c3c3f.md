---
type: file_write
title: Created kilo-aux-models.md reference and updated skill links
description: skill_manage patched model-selection-routing and wrote references/kilo-aux-models.md
resource: agentmemory://observation/obs_muju6pub_caac8a9c3c3f
tags: ["Kilo config", "Hermes aux_models", "kilo.jsonc", "model selection routing", "Apple FM provider", "skill_manage", "file_write"]
timestamp: 2026-09-27T13:10:39.441290+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied two operations: a patch adding a cross-reference to a new documentation file, and a write_file creating `references/kilo-aux-models.md`. The new file documents how to mirror Hermes aux_models into Kilo's kilo.jsonc config, including knob mappings, config precedence rules, an Apple FM provider limitation with the main chat agent, and a verification checklist. Advisory lint warnings were emitted but did not block the operations.

## Facts
- Patched skill "model-selection-routing" to add `references/kilo-aux-models.md` to its linked references section
- Wrote new file `references/kilo-aux-models.md` documenting Hermes aux_tasks → Kilo knob mappings (compression→agent.compaction.model, title_generation→small_model, other small tasks→small_model, vision→per-model attachment)
- Config facts: `~/.config/kilo/kilo.jsonc` (JSON5, global) and `~/.config/kilo/kilo.json` (lower precedence, deep-merged); last duplicate key wins
- Apple FM provider gotcha: main chat agent fails with `apple-fm/system` due to ~484 MCP tools exceeding the FM server's 56-tool cap; compaction/title agents work fine
- Verification commands: `kilo config check`, `kilo debug agent compaction`, `kilo run --agent compaction -m apple-fm/system`, `kilo run --agent title -m kilo/kilo-auto/free`
- Backup created: `~/.config/kilo/kilo.jsonc.bak-aux-20260927`
- Lint warnings: dangling-reference (resolved by write), description-length (165 chars, truncates past 60), missing-metadata (frontmatter `metadata.hermes.tags`, `related_skills`)

## Concepts
- Kilo config
- Hermes aux_models
- kilo.jsonc
- model selection routing
- Apple FM provider
- skill_manage

## Files
- `references/kilo-aux-models.md`
- `model-selection-routing`

_Importance: 5 · Confidence: 1_
