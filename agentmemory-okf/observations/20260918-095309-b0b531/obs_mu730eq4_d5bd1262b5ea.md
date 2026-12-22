---
type: Observation
title: Loaded Hermes profile sync procedure for MCP and skills
description: Skill hermes-profile-sync describes mirroring global Hermes config into sibling profiles
resource: agentmemory://observation/obs_mu730eq4_d5bd1262b5ea
tags: ["Hermes profiles", "MCP server synchronization", "YAML configuration merge", "skill category synchronization", "config backup and surgical text editing", "observation"]
timestamp: 2026-09-18T14:56:41.353953+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 7
confidence: 1
---
# Summary

The agent loaded the hermes-profile-sync skill, which defines how to mirror global Hermes MCP servers and skills into sibling profiles. The key risk is treating the small per-profile config as the source or rewriting YAML wholesale, so the procedure emphasizes backup, surgical mcp_servers block replacement, and verification.

## Facts
- Skill hermes-profile-sync version 1.0.0 by davec, MIT license, tags hermes config profiles mcp skills sync.
- Purpose is to sync this profile's MCP servers and skills into every other Hermes profile, based on a real run that duplicated 21 desktop-app servers and 38 skill categories into 8 sibling profiles.
- Source of truth is the global ~/.hermes/config.yaml, with an mcp_servers block around line 775 containing 18-21 native servers; the desktop app's pasted mcpServers JSON is YAML on disk with @url:/@file: markers and is not a separate file.
- profiles/default/config.yaml is a separate smaller per-profile gateway config with 2 servers and does not reflect the live desktop session; do not treat it as source.
- Global skills root is ~/.hermes/skills with 38 categories; per-profile skills live at ~/.hermes/profiles/<name>/skills.
- Before editing, back up every target with a timestamped config.yaml.bak-sync file.
- Merge mcp_servers by loading both YAMLs and setting merged = dict(profile_mcp); merged.update(global_mcp), so global wins on key collisions while profile-only servers are preserved.
- Profile-only servers include mcp-router, BetterTouchTool, linear, and comfyui; agentmemory switches to the MCP_Local/.../standalone.mjs form with AGENTMEMORY_SECRET, and ollama-router switches to the global Python path.
- Write back by replacing only the mcp_servers: block lines from ^mcp_servers:$ to the next non-indented line, re-indenting the dumped map by 2 spaces; never yaml.safe_dump the whole file because it strips comments and order.
- Re-parse the result with yaml.safe_load to confirm it still loads.
- Copy missing skill categories by comparing global and profile skill listings and using shutil.copytree for each missing category; keep profile-only categories, and external_dirs such as ~/sources/hermes-knowledge/skills usually already match.
- Do not create a new narrow skill per sync; reuse hermes-profile-sync. Use autonomous-ai-agents/hermes-config-audit for audit-only inspection and hermes config edit for editing one profile's own settings.
- The returned skill content was truncated before the full verification and pitfalls sections.

## Concepts
- Hermes profiles
- MCP server synchronization
- YAML configuration merge
- skill category synchronization
- config backup and surgical text editing

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 7 · Confidence: 1_
