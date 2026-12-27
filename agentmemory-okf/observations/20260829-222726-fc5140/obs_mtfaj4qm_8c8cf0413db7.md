---
type: CommandRun
title: Explored Hermes CLI quick command / slash command invocation
description: Searched hermes_cli/*.py and ran hermes --help to find quick command runner
resource: agentmemory://observation/obs_mtfaj4qm_8c8cf0413db7
tags: ["Hermes CLI subcommands", "slash commands", "quick command runner", "commandrun"]
timestamp: 2026-08-30T04:09:39.257404+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

Investigated how the Hermes CLI invokes quick/slash commands by grepping hermes_cli/*.py for quick_command, quick-command, and slash patterns (no matches) and inspecting hermes --help output. The CLI has no 'quick' subcommand and 'help' is not valid, suggesting quick commands may be handled elsewhere or via a different mechanism.

## Facts
- Working directory: /Users/davec/.hermes
- grep for quick_command|quick-command|slash in hermes_cli/*.py returned no matches
- hermes help is invalid; 'help' is not a recognized subcommand
- hermes --help lists subcommands: chat, model, moa, fallback, worktree, browser, secrets, egress, migrate, gateway, proxy, lsp, setup, whatsapp, whatsapp-cloud, slack, send, login, logout, auth, status, pause, resume, cron, sync, webhook, peer, portal, kanban, project, hooks, doctor, verify, security, approvals, dump, debug, backup, checkpoints, import, import-agent, config, skin, console, pairing, skills, bundles, plugins, curator, pets, journey, learning, memory-graph, memory, tools, computer-use, mcp, sessions, insights, monitoring, claw, update, uninstall, acp, profile, completion, dashboard, serve, desktop, gui, logs, prompt-size
- No 'quick' subcommand exists in the Hermes CLI
- Global flags include: -z PROMPT, -m MODEL, --provider, --reasoning, -t TOOLSETS, --tui, --cli, --dev, --safe-mode, --yolo

## Concepts
- Hermes CLI subcommands
- slash commands
- quick command runner

## Files
- `hermes_cli/*.py`

_Importance: 3 · Confidence: 1_
