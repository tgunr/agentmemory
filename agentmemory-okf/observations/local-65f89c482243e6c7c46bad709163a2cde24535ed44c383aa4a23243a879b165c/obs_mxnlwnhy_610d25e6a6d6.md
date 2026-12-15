---
type: CommandRun
title: Explore kilo CLI help and available free models
description: Investigating kilo CLI options and model availability
resource: agentmemory://observation/obs_mxnlwnhy_610d25e6a6d6
tags: ["CLI arguments", "LLM model providers", "session management", "kilo CLI", "commandrun"]
timestamp: 2026-12-14T18:29:04.630799+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The user executed a command to inspect the 'kilo' CLI help output and list available free models. This was done to understand how to invoke models and manage sessions via the kilo tool.

## Facts
- The 'kilo run' command supports several options including --model, --agent, --session, --fork, and --thinking.
- Available free models include 'kilocode/kilo-auto/free', 'kilocode/liquid/lfm-3-1.7b:free', and 'kilocode/nvidia/nemotron-3.5-super-vl:free'.
- The CLI supports basic auth via --username and --password (defaults to KILO_SERVER_USERNAME/PASSWORD).
- The --thinking flag can be used to show reasoning/thinking blocks.

## Concepts
- CLI arguments
- LLM model providers
- session management
- kilo CLI

_Importance: 3 · Confidence: 1_
