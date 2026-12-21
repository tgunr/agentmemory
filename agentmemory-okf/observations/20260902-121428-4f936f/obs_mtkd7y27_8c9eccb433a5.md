---
type: Error
title: Skill patch to 'optimize' refused: not curator-managed
description: Attempted to document /optimize behavior and /apply quick commands; skill_manage rejected the patch.
resource: agentmemory://observation/obs_mtkd7y27_8c9eccb433a5
tags: ["skill curation", "Hermes agent", "/optimize command", "MCP servers", "quick_commands", "hermes config set", "curator-managed skills", "error"]
timestamp: 2026-09-02T17:23:47.115821+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 2
confidence: 1
---
# Summary

A skill_manage patch tried to add operational notes about /optimize, including the warning that --apply-last actually applies changes. The patch was refused because the skill is user-owned rather than curator-managed, so nothing was written. The documented recovery path is to adopt the skill with `hermes curator adopt optimize` or edit it through the sanctioned CLI.

## Facts
- Attempted a patch to skill 'optimize' adding notes that cold Ollama load makes /optimize slow (≈27s) and the gateway command.dispatch handler has a 120s cap.
- Attempted to document that --apply-last is NOT a dry-run: it calls the same apply() as --apply, flips the whole mcp_servers enabled-map immediately, and prints the /model command; use --last (show-only) to inspect a saved suggestion.
- Planned follow-up quick commands quick_commands.apply and quick_commands.apply-show configured via `hermes config set`, since the patch tool refuses to edit ~/.hermes/config.yaml (security guard); installed on davec's machine 2026-09-02.
- Patch failed: skill 'optimize' is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation. Run `hermes curator adopt optimize` to opt it in.
- No skill changes were applied.

## Concepts
- skill curation
- Hermes agent
- /optimize command
- MCP servers
- quick_commands
- hermes config set
- curator-managed skills

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
