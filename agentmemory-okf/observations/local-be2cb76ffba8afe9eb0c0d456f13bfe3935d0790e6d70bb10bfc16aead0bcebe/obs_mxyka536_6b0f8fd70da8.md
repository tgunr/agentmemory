---
type: CommandRun
title: Inspected Hermes agent log for kanban dispatcher and plugin issues
description: Read /home/davec/.hermes/logs/agent.log between 03:49 and 04:10 to diagnose stuck kanban queue
resource: agentmemory://observation/obs_mxyka536_6b0f8fd70da8
tags: ["kanban dispatcher stuck", "auxiliary client model routing", "dashboard auth plugin registration", "plugin tool override capability denial", "terminal environment provider cua", "log inspection with sed and grep", "commandrun"]
timestamp: 2026-12-22T10:29:02.658457+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal log inspection revealed the Hermes kanban dispatcher was stuck: its ready queue stayed non-empty for six ticks without spawning workers, which is the key operational issue. The log also showed auxiliary model routing through Kilo's gateway, dashboard basic-auth plugin registration, and plugin tool-override capability denials. These details matter for diagnosing the dispatcher stall and plugin permission configuration.

## Facts
- Command grepped logs/agent.log in /home/davec/.hermes for tool/command/kanban/terminal/user keywords and showed log lines from 03:49 to 04:10.
- Auxiliary kanban_estimator used custom:kilocode (subquadratic/subq-savant-1.5) and kanban_decomposer used kilocode (subquadratic/subq-savant-1.4) via https://api.kilo.ai/api/gateway/.
- Kanban auto-decompose for [develop] resolved task t_e558747b into a single task (no fanout).
- WARNING: kanban dispatcher stuck with a non-empty ready queue for 6 consecutive ticks but 0 workers spawned; last tick held back with blocker_auth=***; suggested checking profile health (venv, PATH, credentials) and running `hermes kanban list --status ready`.
- hermes_cli.web_server accepted host terminal peer 192.168.88.1 in gated mode with ticket-subprotocol credential.
- Dashboard auth registered global provider 'basic' (Username & Password) and plugin dashboard-auth-basic password provider with username=admin, each twice.
- Plugin capability checks for tools.override were denied for agentmemory_observer, cua-spaces, and hermes-mobile-app-connector; cua-spaces registered as a terminal environment provider (cua).
- Inactive environment cleanup logged for task user-device:8bb0cf33-46bf-4165-a1b4-b5812a61b21b:local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192 at 03:49:23.

## Concepts
- kanban dispatcher stuck
- auxiliary client model routing
- dashboard auth plugin registration
- plugin tool override capability denial
- terminal environment provider cua
- log inspection with sed and grep

## Files
- `/home/davec/.hermes/logs/agent.log`

_Importance: 3 · Confidence: 1_
