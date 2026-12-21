---
type: CommandRun
title: Grep profile.py for description handling
description: Inspected hermes_cli/profiles.py to understand profile description fields and creation logic
resource: agentmemory://observation/obs_mupvwlia_3fafcf13e4b7
tags: ["Python profile metadata", "profile.yaml", "description_auto flag", "CLI profile creation", "commandrun"]
timestamp: 2026-10-01T18:45:23.552197+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A grep of hermes_cli/profiles.py revealed how profile descriptions and their auto-generated flag are stored in profile.yaml and updated during profile creation. This clarifies that descriptions are written last in the creation flow to avoid leaving partial metadata on failure.

## Facts
- Line 602-607: Profile model has description: str = "" (1-2 sentence role description from profile.yaml, empty when never described) and description_auto: bool = False (True when description is LLM-generated and not yet user-confirmed).
- Line 851-871: profile.yaml stores per-profile metadata (description, description_auto, display_name, etc.); load function reads description and description_auto from the YAML data.
- Line 901-919: write_profile_meta(profile_dir, *, description, description_auto, ...) updates existing profile metadata, writing description.strip() when description is not None and description_auto as bool when provided.
- Line 1286-1411: profile creation accepts a description parameter (alongside no_alias/no_skills); _finish_profile_layout writes description last via write_profile_meta so a partial-create failure doesn't strand a description file.

## Concepts
- Python profile metadata
- profile.yaml
- description_auto flag
- CLI profile creation

## Files
- `~/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 2 · Confidence: 1_
