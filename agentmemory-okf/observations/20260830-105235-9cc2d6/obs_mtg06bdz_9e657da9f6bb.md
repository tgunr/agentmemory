---
type: file_edit
title: Add config-path-resolution references to optimize skill doc
description: SKILL.md References section expanded with silent-no-op bug docs and probe script
resource: agentmemory://observation/obs_mtg06bdz_9e657da9f6bb
tags: ["configuration path resolution", "silent-no-op bug", "hermes_cli.config.get_config_path", "get_hermes_home()", "file_edit"]
timestamp: 2026-08-30T16:07:31.364036+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A patch edit added two entries to the References section of the optimize skill's SKILL.md. The new references document a silent-no-op configuration bug and provide a probe script to verify config path resolution before applying changes on unfamiliar machines, addressing the risk of "I applied but nothing changed."

## Facts
- Patched `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md` via replace mode
- Added reference to `references/config-path-resolution.md` documenting the silent-no-op bug requiring config resolution to mirror `hermes_cli.config.get_config_path`
- Added reference to `scripts/probe_config_path.py` as a deterministic probe for `get_hermes_home()` and target `config.yaml` before trusting `--apply`
- Lint status: skipped (no linter for .md files)

## Concepts
- configuration path resolution
- silent-no-op bug
- hermes_cli.config.get_config_path
- get_hermes_home()

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
