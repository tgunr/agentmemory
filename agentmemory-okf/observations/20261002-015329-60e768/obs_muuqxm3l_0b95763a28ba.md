---
type: CommandRun
title: Apply command pinning across Hermes profiles
description: qc-apply-pin.py --apply routed commands to SYSPY or VENV in all profile configs
resource: agentmemory://observation/obs_muuqxm3l_0b95763a28ba
tags: ["command pinning", "Hermes profile configuration", "interpreter routing SYSPY VENV", "commandrun"]
timestamp: 2026-10-05T04:25:03.773396+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

The qc-apply-pin.py script applied command-to-interpreter pinning across all Hermes configuration profiles. Most commands are pinned to system Python (SYSPY), while apply/apply-show/optimize are pinned to the virtual environment (VENV). This ensures consistent interpreter selection per command across base and profile-specific configs.

## Facts
- Script /tmp/qc-apply-pin.py ran in APPLY mode with stamp 20261004-232502
- Modified 7 config files: ~/.hermes/config.yaml and 6 profile configs (ai, cc, default, designer, ollama, systems)
- Commands routed to SYSPY: action, am, classify, coding, general, model-switch, project-detect, project-list, project-stats, research, route, session-merge, session-move, session-transfer, pu, topmem, token-audit
- Commands routed to VENV: apply, apply-show, optimize
- Command line counts vary by profile: 7 (base), 17 (ai/designer/ollama/systems), 18 (cc/default)

## Concepts
- command pinning
- Hermes profile configuration
- interpreter routing SYSPY VENV

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 6 · Confidence: 1_
