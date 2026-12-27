---
type: CommandRun
title: Explored hermes CLI subcommands and model options
description: Listing available CLI commands and model command flags
resource: agentmemory://observation/obs_mtlobo7a_533ca39c4614
tags: ["CLI subcommands", "model selection", "OAuth login", "commandrun"]
timestamp: 2026-09-03T15:22:22.911680+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

Inspected the hermes CLI help to identify available subcommands and the options for the model command. Confirmed model selection is interactive with optional Nous OAuth login flags, and noted other utility commands (chat, send, cron, config, mcp, sessions, prompt-size).

## Facts
- hermes CLI subcommands include: chat, model, send, cron, config, mcp, sessions, prompt-size
- hermes model is interactive provider/model selector with OAuth options for Nous login
- model command supports --refresh, --portal-url, --inference-url, --client-id, --scope, --no-browser, --timeout, --ca-bundle, --insecure
- send command is used for scripted message delivery to configured platforms

## Concepts
- CLI subcommands
- model selection
- OAuth login

_Importance: 2 · Confidence: 1_
