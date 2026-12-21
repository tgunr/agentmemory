---
type: CommandRun
title: Staged /projects slash command files across CLI, gateway, desktop, and TUI
description: git add of 22 feature files followed by git status --short
resource: agentmemory://observation/obs_mvwp1g99_dc2378cfd70f
tags: ["git staging", "slash commands", "projects switcher", "CLI session management", "TUI slash command registry", "gateway session commands", "cross-layer feature implementation", "commandrun"]
timestamp: 2026-10-31T17:47:18.281549+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

The agent staged the complete set of files implementing a projects slash command feature across the CLI, gateway, desktop slash registry, and TUI (including a projects picker component, domain module, and three test suites). Git status confirms all 22 feature files are staged while unrelated Ollama and docs edits remain unstaged, indicating a scoped commit preparation.

## Facts
- Command ran in cwd /Users/davec/.hermes/hermes-agent with exit code 0.
- Staged modified files: apps/desktop/src/lib/desktop-slash-registry.json, gateway/run_busy.py, gateway/session_commands.py, gateway/slash_commands_session.py, hermes_cli/cli_session_mixin.py, hermes_cli/commands.py, hermes_cli/commands_platforms.py, ui-tui/src/app/interfaces.ts, ui-tui/src/app/overlayStore.ts, ui-tui/src/app/slash/registry.ts, ui-tui/src/app/slash/canonicalSessionControls.ts, ui-tui/src/components/appOverlays.tsx, ui-tui/src/i18n/en/pickers.ts.
- Staged new files (A): hermes_cli/projects_switch.py, tests/gateway/test_projects_slash_command.py, tests/hermes_cli/test_projects_command.py, ui-tui/src/__tests__/projectsSlashCommand.test.ts, ui-tui/src/app/slash/commands/projects.ts, ui-tui/src/components/projectsPicker.tsx, ui-tui/src/domain/projects.ts.
- Unstaged unrelated modifications still present: agent/agent_init_ollama.py, hermes_cli/config_defaults.py, tests/agent/test_ollama_num_ctx.py, website/docs/integrations/providers.md.
- Feature adds a projects slash command spanning Python CLI, gateway, desktop registry, and TUI picker/domain layers with tests for gateway, CLI, and TUI.

## Concepts
- git staging
- slash commands
- projects switcher
- CLI session management
- TUI slash command registry
- gateway session commands
- cross-layer feature implementation

## Files
- `hermes_cli/projects_switch.py`
- `hermes_cli/commands.py`
- `hermes_cli/commands_platforms.py`
- `hermes_cli/cli_session_mixin.py`
- `gateway/run_busy.py`
- `gateway/session_commands.py`
- `gateway/slash_commands_session.py`
- `apps/desktop/src/lib/desktop-slash-registry.json`
- `tests/gateway/test_projects_slash_command.py`
- `tests/hermes_cli/test_projects_command.py`
- `ui-tui/src/app/interfaces.ts`
- `ui-tui/src/app/overlayStore.ts`
- `ui-tui/src/app/slash/registry.ts`
- `ui-tui/src/app/slash/commands/projects.ts`
- `ui-tui/src/app/slash/canonicalSessionControls.ts`
- `ui-tui/src/components/appOverlays.tsx`
- `ui-tui/src/components/projectsPicker.tsx`
- `ui-tui/src/domain/projects.ts`
- `ui-tui/src/i18n/en/pickers.ts`
- `ui-tui/src/__tests__/projectsSlashCommand.test.ts`

_Importance: 4 · Confidence: 1_
