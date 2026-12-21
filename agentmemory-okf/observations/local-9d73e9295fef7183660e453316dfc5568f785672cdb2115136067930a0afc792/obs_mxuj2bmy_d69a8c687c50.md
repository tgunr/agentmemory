---
type: CommandRun
title: Listed files in amazon-access skill directory
description: find command enumerating skill integration files
resource: agentmemory://observation/obs_mxuj2bmy_d69a8c687c50
tags: ["skill directory structure", "amazon-access integration", "Python package layout", "file discovery", "commandrun"]
timestamp: 2026-12-19T14:43:53.578316+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 2
confidence: 1
---
# Summary

Enumerated the structure of the amazon-access skill integration directory to three levels deep. Confirms the skill is organized as a documentation wrapper (SKILL.md, references/) around a Python package located under scripts/amazon-access/ with its own docs, pyproject.toml, config example, source, scripts, and tests.

## Facts
- Command: find /home/davec/.hermes/skills/integrations/amazon-access -maxdepth 3 | head -50, exit_code 0
- Top-level has SKILL.md, references/ (DESIGN.md, README.md), and scripts/
- scripts/ contains offline_demo.py and python package directory amazon-access/
- package amazon-access/ contains README.md, SKILL.md, DESIGN.md, pyproject.toml, config.example.toml, .gitignore, src/, scripts/, tests/
- Duration 1567ms; no errors

## Concepts
- skill directory structure
- amazon-access integration
- Python package layout
- file discovery

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access`
- `/home/davec/.hermes/skills/integrations/amazon-access/SKILL.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/references/DESIGN.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/references/README.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/offline_demo.py`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/README.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/SKILL.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/DESIGN.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/pyproject.toml`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/config.example.toml`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/.gitignore`

_Importance: 2 · Confidence: 1_
