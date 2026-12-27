---
type: file_edit
title: Documented interim sync workaround for Hermes profile quick_commands
description: Updated SKILL.md with verified script, workflow, and symlink pitfall
resource: agentmemory://observation/obs_mtf7on9z_ebe60a82cc3e
tags: ["Hermes config layering", "profile configuration synchronization", "quick_commands", "ruamel.yaml", "YAML symlink pitfall", "config automation script", "file_edit"]
timestamp: 2026-08-30T02:49:57.714926+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 6
confidence: 1
---
# Summary

The patch added a documented interim workaround to the Hermes config-layering skill because profiles remain standalone until the layered loader ships. It records a verified sync script that treats the root config as canonical for quick_commands and warns against symlinking YAML sections. This matters for resuming work so shared commands stay consistent without breaking per-profile settings.

## Facts
- Patched /Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md to add an interim workaround section and update Status.
- Recorded that quick_commands /classify, /route, and /optimize must be identical across all 10 configs and were hand-unified in commit ba991d6.
- Documented operational script ~/.hermes/scripts/sync-quick-commands.py as round-trip safe via ruamel.yaml, dry-run by default, with --apply to write; SHARED_CMDS is classify, route, optimize.
- Workflow: edit root ~/.hermes/config.yaml with hermes config set quick_commands.classify.command, run python3 ~/.hermes/scripts/sync-quick-commands.py --apply, then rerun without --apply to verify all 10 report [ok] in sync.
- Pitfall: a YAML section cannot be symlinked because symlinks are whole-file only; symlinking a profile config.yaml to root would fuse model, providers, and command settings and destroy the standalone layout. The hermes config set -p profile trap means the script must edit profile config.yaml files directly.
- Round-trip proof: editing root and syncing copied values to all 9 profiles; reverting root and syncing reverted all; grep confirmed no stray test marker.
- Status: layered loader design captured 2026-08-13 but not implemented; user said just save it for now. Next steps are prototype in ~/.hermes/hermes-agent with a temp HERMES_HOME, prove layered resolution, add E2E tests, then optionally open an upstream PR to NousResearch/hermes-agent.

## Concepts
- Hermes config layering
- profile configuration synchronization
- quick_commands
- ruamel.yaml
- YAML symlink pitfall
- config automation script

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md`
- `/Users/davec/.hermes/scripts/sync-quick-commands.py`

_Importance: 6 · Confidence: 1_
