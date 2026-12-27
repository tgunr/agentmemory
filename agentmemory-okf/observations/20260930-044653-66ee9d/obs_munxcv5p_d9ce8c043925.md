---
type: discovery
title: Hermes CLI --help enumerates subcommands and global flags
description: Ran hermes --help via terminal tool to inspect available commands
resource: agentmemory://observation/obs_munxcv5p_d9ce8c043925
tags: ["CLI help interface", "Hermes Agent commands", "command-line interface", "discovery"]
timestamp: 2026-09-30T09:50:29.819531+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The agent inspected the Hermes Agent CLI by running `hermes --help`, revealing a large vocabulary of subcommands covering chat, model selection, integrations (WhatsApp, Slack), security auditing, backup/restore, configuration, and emergency controls, plus numerous global flags. This establishes the available command surface for future Hermes operations.

## Facts
- Executed `hermes --help 2>&1 | head -60` through the terminal tool; command succeeded
- Positional subcommands include: chat, model, moa, fallback, worktree, browser, secrets, egress, migrate, codex-runtime, gateway, proxy, lsp, setup, whatsapp, whatsapp-cloud, slack, send, logout, auth, status, pause, resume, cron, sync, webhook, peer, portal, kanban, project, hooks, doctor, verify, security, approvals, dump, debug, backup, checkpoints, import, import-agent, config, skin, console, pairing, skills
- Global flags include: -h, --version, -z PROMPT, --usage-file PATH, -m MODEL, --provider PROVIDER, --reasoning LEVEL, -t TOOLSETS, --resume SESSION, --no-restore-cwd, --in DIR, --continue [SESSION_NAME], --worktree, --accept-hooks, --skills SKILLS, --yolo, --pass-session-id, --ignore-user-config, --ignore-rules, --safe-mode, --tui, --native, --cli, --dev
- Output was truncated after the `skills` command entry

## Concepts
- CLI help interface
- Hermes Agent commands
- command-line interface

_Importance: 4 · Confidence: 1_
