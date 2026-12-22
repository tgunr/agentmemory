---
type: CommandRun
title: Explored hermes CLI help output
description: Ran `hermes --help` to list available subcommands and flags
resource: agentmemory://observation/obs_mtk5scre_5bd97fea868b
tags: ["hermes CLI", "AI assistant command-line interface", "tool-calling agent", "commandrun"]
timestamp: 2026-09-02T13:55:42.356357+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

Ran `hermes --help` to discover the CLI structure of the Hermes Agent tool. The help output revealed dozens of subcommands spanning AI chat, configuration, integrations (WhatsApp, Slack), security, memory management, MCP, and system utilities, along with a set of global flags for model selection, provider configuration, and session control.

## Facts
- hermes is described as "Hermes Agent - AI assistant with tool-calling capabilities"
- Global flags include: -h, --version, -z PROMPT, --usage-file PATH, -m MODEL, --provider PROVIDER, --reasoning LEVEL, -t TOOLSETS, --resume SESSION, --no-restore-cwd, --in DIR, --continue [SESSION_NAME], --worktree, --accept-hooks, --skills SKILLS, --yolo, --pass-session-id, --ignore-user-config, --ignore-rules, --safe-mode, --tui, --cli, --dev
- Major subcommands include: chat, model, moa, fallback, worktree, browser, secrets, egress, migrate, gateway, proxy, lsp, setup, whatsapp, whatsapp-cloud, slack, send, login, logout, auth, status, pause, resume, cron, sync, webhook, peer, portal, kanban, project, hooks, doctor, verify, security, approvals, dump, debug, backup, checkpoints, import, import-agent, config, skin, console, pairing, skills, bundles, plugins, curator, pets, journey, learning, memory-graph, memory, tools, computer-use, mcp, sessions, insights, monitoring, claw, update, uninstall, acp, profile, completion, dashboard, serve, desktop, gui, logs, prompt-size
- Output was truncated after the `security` subcommand description

## Concepts
- hermes CLI
- AI assistant command-line interface
- tool-calling agent

## Files
- `hermes`

_Importance: 5 · Confidence: 1_
