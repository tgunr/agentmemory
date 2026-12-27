---
type: CommandRun
title: Blocked demo run of opportunity_scanner due to shell redirection
description: Single-query Hermes turn; dangerous-command approval not available
resource: agentmemory://observation/obs_mxw361lg_cc7307dec144
tags: ["command safety / approval gating", "single-query mode", "opportunity_scanner CLI", "commandrun"]
timestamp: 2026-12-20T16:54:25.684052+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

The demo invocation of the opportunity_scanner CLI was blocked before execution because it used a heredoc redirection to write config.yaml, which the safety layer flags as dangerous in single-query mode. No scanner output was produced; an alternative file-write method (e.g., Python open()) is needed to proceed.

## Facts
- Command attempted to create a temp demo directory, write config.yaml via heredoc, and run `python3 -m opportunity_scanner run --once --config ... --offline --since-hours 24`.
- Execution was blocked with exit_code -1 because the command used redirection to overwrite config/env files.
- Working directory was /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base.
- Config intended sources: web-hn-rss, web-example, web-dead (dead localhost), reddit-lasercutting (disabled); topics laser-cutting, cnc, sign-making, cabinetry, automation.

## Concepts
- command safety / approval gating
- single-query mode
- opportunity_scanner CLI

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base`

_Importance: 4 · Confidence: 1_
