---
type: CommandRun
title: Check managed-worker process and log status
description: Terminal command inspecting PIDs 3150614/3149717 and tailing ~/.hermes/logs/managed-worker.log
resource: agentmemory://observation/obs_mxud3lip_c5116aea719d
tags: ["process monitoring", "MCP tool name truncation", "Cloudflare provider retry", "model compression threshold", "hermes managed worker", "commandrun"]
timestamp: 2026-12-19T11:56:55.345896+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command checked two Hermes worker processes and tailed the managed-worker log. The managed_worker process (PID 3150614) is active with 8.2% CPU and 683MB RSS. The log reveals MCP tool names being hash-truncated due to a 64-character provider limit, repeated Cloudflare provider unavailability with automatic retries, and an auto-lowered compression threshold from 1,677,721 to 262,144 tokens for the kilocode compression model.

## Facts
- PID 3150614 runs agent.managed_worker: elapsed 21:53, 8.2% CPU, 683636 KB RSS, state Ssl
- PID 3149717 runs hermes_cli.kanban_worker_client: elapsed 21:59, 0.0% CPU, 47868 KB RSS, state Ssl
- MCP tool names exceeding the 64-char provider limit are shortened to deterministic hash-suffixed names (e.g., federationGrants_list 66 chars, samlCertificate_create 67 chars, riskScoring_integrations_references_get 66 chars)
- Cloudflare provider temporarily unavailable with automatic retry cycles 1/5 through 3/5 observed in log
- Compression threshold auto-lowered from 1,677,721 to 262,144 tokens for subq-savant-1.4 (kilocode) model to match context size
- config.yaml edit suggested to make threshold change permanent via larger compression model or threshold: 0.06
- Command duration 5558 ms, exit code 0, no error

## Concepts
- process monitoring
- MCP tool name truncation
- Cloudflare provider retry
- model compression threshold
- hermes managed worker

## Files
- `~/.hermes/logs/managed-worker.log`
- `config.yaml`

_Importance: 5 · Confidence: 1_
