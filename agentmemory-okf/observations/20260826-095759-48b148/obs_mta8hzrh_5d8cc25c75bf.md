---
type: CommandRun
title: Located tq_switch.sh and tq-stop references
description: Terminal search across user filesystem and Hermes config
resource: agentmemory://observation/obs_mta8hzrh_5d8cc25c75bf
tags: ["shell script discovery", "tq_switch", "tq-stop slash command", "turboquant CLI", "commandrun"]
timestamp: 2026-08-26T15:13:56.034862+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A terminal search was run to locate the tq_switch.sh script and any tq-stop slash command definitions. The actual script lives in the turboquant-mlx-work project directory, while multiple Hermes system files reference tq_switch or tq-stop, suggesting it is integrated as a command or tool within that environment.

## Facts
- Found real tq_switch.sh at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- No tq_switch* files found under /usr/local/bin or /opt
- References to tq_switch/tq-stop/tq_stop exist in /Users/davec/.hermes/config.yaml, state.db, verification_evidence.db, pastes, and terminal cache logs
- Command exit code was 0 with no error output

## Concepts
- shell script discovery
- tq_switch
- tq-stop slash command
- turboquant CLI

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/verification_evidence.db`
- `/Users/davec/.hermes/pastes/paste_1_214028.txt`
- `/Users/davec/.hermes/cache/terminal-output/out-1787739532-27156-ba10.log`

_Importance: 5 · Confidence: 1_
