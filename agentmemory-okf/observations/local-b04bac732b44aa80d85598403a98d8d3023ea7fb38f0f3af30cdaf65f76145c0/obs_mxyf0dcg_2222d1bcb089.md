---
type: CommandRun
title: Inspected `hermes gateway` CLI subcommands and options
description: Ran `hermes gateway --help` to discover gateway management commands for messaging platforms
resource: agentmemory://observation/obs_mxyf0dcg_2222d1bcb089
tags: ["Hermes gateway CLI", "messaging gateway (Telegram, Discord, WhatsApp, Weixin)", "systemd/launchd service management", "WebSocket client tickets", "profile gateways", "shell hook auto-approval", "commandrun"]
timestamp: 2026-12-22T08:01:28.720734+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 2
confidence: 1
---
# Summary

The agent ran the gateway help command to map the available CLI surface for managing the messaging gateway. The output documented service lifecycle, profile listing, platform setup, migration, and enrollment commands, plus a hook auto-approval flag. This gives a reference for later scripting or troubleshooting gateway operations.

## Facts
- Command exited with code 0 and produced no errors; output was limited to the first 40 lines via `head -40`.
- `hermes gateway` manages a messaging gateway supporting Telegram, Discord, WhatsApp, Weixin, and more.
- Available subcommands: run, ensure, attach, service-status, tickets, start, stop, relaunch-decision, restart, status, install, uninstall, list, setup, migrate-legacy, migrate, enroll.
- `run` runs the gateway in foreground (recommended for WSL and Docker); `install`/`start`/`stop`/`restart`/`status` manage the systemd/launchd background service.
- `attach` and `tickets` provide a local client with the gateway WebSocket URL and a single-use ticket for SSH-reachable access.
- `list` shows all profiles and their gateway status; `setup` configures messaging platforms; `enroll` enrolls the gateway with a relay connector and writes relay auth credentials to `.env`.
- `migrate-legacy` removes legacy hermes.service units from pre-rename installs; `migrate` consolidates profile gateways or previews a backend migration.
- Global option `--accept-hooks` auto-approves unseen shell hooks without a TTY prompt (equivalent to HERMES_ACCEPT_HOOKS=1 / hooks_auto_accept: true).

## Concepts
- Hermes gateway CLI
- messaging gateway (Telegram, Discord, WhatsApp, Weixin)
- systemd/launchd service management
- WebSocket client tickets
- profile gateways
- shell hook auto-approval

_Importance: 2 · Confidence: 1_
