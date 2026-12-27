---
type: CommandRun
title: Inspect Hermes skills directory and config
description: Listed ~/.hermes/skills/media/ and checked config.yaml skills_hub settings
resource: agentmemory://observation/obs_mxyyjeu2_428bbe247b97
tags: ["skills directory structure", "skills_hub configuration", "hermes skills", "commandrun"]
timestamp: 2026-12-22T17:08:09.818966+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

The terminal command explored the Hermes skills media directory structure and configuration, revealing installed skills (spotify, media-tools) and the skills_hub configuration pointing to kilo-auto/efficient model. This helps understand where new skills from skill_manage land and how the skills hub is configured.

## Facts
- ~/.hermes/skills/media/ contains DESCRIPTION.md, media-tools, and spotify directories
- media-tools directory contains references and SKILL.md
- config.yaml skills_hub section sets model to kilo-auto/efficient with empty api_key and base_url
- Config references skills, stt, terminal, and todo categories

## Concepts
- skills directory structure
- skills_hub configuration
- hermes skills

## Files
- `~/.hermes/skills/media/DESCRIPTION.md`
- `~/.hermes/skills/media/media-tools/`
- `~/.hermes/skills/media/media-tools/SKILL.md`
- `~/.hermes/skills/media/media-tools/references`
- `~/.hermes/skills/media/spotify/`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
