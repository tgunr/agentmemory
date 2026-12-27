---
type: FileRead
title: Read webhook_ingress.py source code
description: First 80 lines of the receipt-only adapter ingress module
resource: agentmemory://observation/obs_mxuaxr8w_5aaf4aa37c35
tags: ["webhook ingress", "authority-based delivery", "parked profile refusal", "producer scope context manager", "fileread"]
timestamp: 2026-12-19T10:56:23.600567+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The agent inspected the beginning of webhook_ingress.py to understand how webhook ingress is authorized. The module implements authority-gated delivery: producer_scope resolves the runner session authority, canonicalizes the source profile, resolves the runtime home, and yields the serving authority, refusing parked or unserved profiles with appropriate exceptions.

## Facts
- Read ~/.hermes/hermes-agent/gateway/platforms/webhook_ingress.py via terminal sed command
- Module is documented as receipt-only adapter ingress where authority, not HTTP/WS task, owns execution
- Contains producer_scope async context manager that authorizes delivery via authority_for_home and raises AuthorityRefusal on profile mismatch or refusal
- Contains _refuse_parked helper that raises ParkedProfileRefusal for parked profiles (retryable, runtime_draining)
- Contains parked_profile_refusal function returning 503 for webhooks whose profile is not currently served
- Imports authority_store from gateway.platforms.api_server_store and AuthorityRefusal from persistence

## Concepts
- webhook ingress
- authority-based delivery
- parked profile refusal
- producer scope context manager

## Files
- `~/.hermes/hermes-agent/gateway/platforms/webhook_ingress.py`

_Importance: 3 · Confidence: 1_
