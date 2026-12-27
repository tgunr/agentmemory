---
type: CommandRun
title: hermes CLI gateway and config help output
description: Ran `hermes gateway --help` and `hermes config --help` in /Users/davec
resource: agentmemory://observation/obs_mt9yos3z_fcd8c7f09d0e
tags: ["CLI tool help", "Hermes Agent", "messaging gateway", "configuration management", "commandrun"]
timestamp: 2026-08-26T10:39:16.557378+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Retrieved help text for the hermes CLI gateway and config commands. The gateway supports managing multiple messaging platforms and installing as systemd/launchd service, while config provides full read/write configuration management.

## Facts
- `hermes gateway` manages messaging gateway (Telegram, Discord, WhatsApp, Weixin, and more)
- Gateway subcommands: run, start, stop, restart, status, install, uninstall, list, setup, migrate-legacy, enroll
- `--accept-hooks` auto-approves unseen shell hooks without TTY prompt (equals HERMES_ACCEPT_HOOKS=1 / hooks_auto_accept: true)
- `hermes config` manages Hermes Agent configuration
- Config subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- Exit code 0, no errors

## Concepts
- CLI tool help
- Hermes Agent
- messaging gateway
- configuration management

_Importance: 3 · Confidence: 1_
