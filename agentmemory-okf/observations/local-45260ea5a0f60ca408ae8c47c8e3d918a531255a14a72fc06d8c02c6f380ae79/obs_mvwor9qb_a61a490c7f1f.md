---
type: CommandRun
title: Shared projects_switch.py module introduced; TUI slash registry gains projects commands
description: cd ~/.hermes/hermes-agent; inspected project-switching helpers and git diff
resource: agentmemory://observation/obs_mvwor9qb_a61a490c7f1f
tags: ["shared project switching helpers", "TUI slash command registry", "multi-surface CLI/TUI/Desktop/gateway unification", "hermes_cli/projects_switch.py", "commandrun"]
timestamp: 2026-10-31T17:39:23.262028+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 7
confidence: 1
---
# Summary

A new shared module hermes_cli/projects_switch.py centralizes project resolution and list rendering so the TUI, Desktop, CLI, and gateway agree on which folder a project opens into and what the list looks like. The git diff confirms broad coordinated changes across CLI session handling, gateway session/slash commands, and TUI slash command registry, which now registers projectsCommands. This is an architectural unification of project switching across all client surfaces.

## Facts
- hermes_cli/projects_switch.py is 58 lines and provides shared project listing/switching helpers (primary_path, resolve, holds, lines) for TUI, Desktop, CLI, and gateway surfaces
- git diff --stat shows 16 files changed, 197 insertions, 10 deletions across CLI session mixin, commands, config, gateway session/slash commands, agent init, TUI interfaces/overlayStore/slash registry/components/i18n, desktop registry, and website docs
- TUI file ui-tui/src/app/slash/registry.ts now imports projectsCommands from './commands/projects.js'
- primary_path precedence mirrors tools/project_tools.py::_primary_path; resolve mirrors project_tools._resolve (exact id/slug/name, then case-insensitive)
- lines() renders one line per project with ● active marker and ← here marker when cwd is below the project folder

## Concepts
- shared project switching helpers
- TUI slash command registry
- multi-surface CLI/TUI/Desktop/gateway unification
- hermes_cli/projects_switch.py

## Files
- `hermes_cli/projects_switch.py`
- `ui-tui/src/app/slash/registry.ts`
- `hermes_cli/cli_session_mixin.py`
- `gateway/slash_commands_session.py`

_Importance: 7 · Confidence: 1_
