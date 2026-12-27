---
type: Error
title: Skill patch rejected: hermes-profile-sync is user-owned
description: Attempted to patch profile-source-of-truth guidance; autonomous curation blocked.
resource: agentmemory://observation/obs_mtf4qmys_c1de76d688bf
tags: ["Hermes profile sync", "MCP server configuration", "active profile config.yaml", "curator-managed skills", "skill patching", "error"]
timestamp: 2026-08-30T01:27:31.773689+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 7
confidence: 1
---
# Summary

An attempted patch to the hermes-profile-sync skill was blocked because the skill is user-owned rather than curator-managed. The patch contained a corrected finding that MCP panel config comes from the active profile's config.yaml, not the global root, but no skill edit was applied. This matters because future profile-sync work must target the correct active-profile config and respect curator ownership.

## Facts
- Patch to skill 'hermes-profile-sync' was refused with: "Refusing background curator patch for skill 'hermes-profile-sync': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation. Run `hermes curator adopt hermes-profile-sync` to opt it in."
- Because the patch was rejected, the skill content was not modified.
- Corrected source-of-truth for MCP servers: the Desktop app MCP panel reflects the active profile's config.yaml, i.e. ~/.hermes/profiles/<active>/config.yaml, not ~/.hermes/config.yaml and not other profiles.
- The gateway spawns a per-profile serve process (`hermes_cli.main --profile <active> serve`); the lit-house icon in the Desktop UI indicates the active profile.
- In-session confirmation: editing profiles/default/config.yaml changed the MCP panel; the root ~/.hermes/config.yaml had a different enabled set and was ignored by the panel.
- Legacy note: an earlier skill version claimed the desktop ran on global ~/.hermes/config.yaml and that profiles/default did not reflect the live session; that is no longer correct for the MCP panel on this machine. Skills and model-provider config may resolve differently, so verify the active profile shown in the Desktop UI.
- Skills roots: global ~/.hermes/skills has 38 categories; per-profile skills are ~/.hermes/profiles/<name>/skills.
- Suggested verification commands include grep -n '^mcp_servers:' ~/.hermes/profiles/default/config.yaml and a Python yaml count for /Users/davec/.hermes/profiles/default/config.yaml.

## Concepts
- Hermes profile sync
- MCP server configuration
- active profile config.yaml
- curator-managed skills
- skill patching

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/config.yaml`
- `~/.hermes/skills`

_Importance: 7 · Confidence: 1_
