---
type: FileRead
title: Read commands.py command registry lines 230-269
description: Offset 230, limit 40 of 2192 lines; shows reload/browser/plugins/info commands plus an unresolved git merge conflict
resource: agentmemory://observation/obs_ms681iqg_5f0eb3d178d7
tags: ["CLI command registry", "CommandDef", "merge conflict resolution", "hermes_cli", "slash commands", "fileread"]
timestamp: 2026-07-29T15:10:20.437118+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

A partial read of the Hermes CLI command registry was performed at offset 230, revealing reload/skill/browser/plugin registrations and the Info-category command table. The read surfaced an unmerged git conflict left over from a /route slash-command feature commit, so the file likely fails to parse as valid Python until the conflict is resolved.

## Facts
- File /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py has 2192 lines and is 95255 bytes; the read returned only lines 230-269.
- Lines 230-244 register CLI commands in the "Tools & Skills" category: reload (reload .env into running session, cli_only), reload-mcp (alias reload_mcp, reload MCP servers from config), reload-skills (alias reload_skills, re-scan ~/.hermes/skills/), browser (CDP connect/disconnect/status, cli_only), and plugins (list installed plugins, cli_only).
- Lines 245-251 contain an unresolved git merge conflict between HEAD and commit 2ef361c7b (feat(cli): /route slash command for prompt-time routing recommendation); the conflict block adds CommandDef entries for shell (execute shell command directly, cli_only) and route (prompt-time routing recommendation with args_hint for prompt).
- Lines 253-269 register "Info" commands: commands (paginated browse, gateway_only), help, restart (gateway_only, drains active runs then restarts gateway), usage (reset [--force] redeems a banked Codex limit reset), subscription (alias upgrade, cli_only), topup, insights [days], platforms (alias gateway, cli_only), and platform (pause/resume/list a failing gateway platform, gateway_only).

## Concepts
- CLI command registry
- CommandDef
- merge conflict resolution
- hermes_cli
- slash commands

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_
