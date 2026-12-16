---
type: CommandRun
title: Search for email delivery mechanisms and gateway configuration
description: Investigating SMTP/email handling in gateway and delivery.py
resource: agentmemory://observation/obs_mxowg0bv_7c1ae0e1a583
tags: ["message delivery", "gateway configuration", "email adapters", "SMTP", "commandrun"]
timestamp: 2026-12-15T16:11:50.059015+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The agent executed a compound command to locate email-related code in delivery.py, list relevant adapters in the gateway directory, and inspect the gateway section of the global config. This is part of an investigation into how the system handles message delivery/emailing.

## Facts
- The directory ~/.hermes/hermes-agent/gateway/ contains adapters: run_adapters.py, run_adapters_recovery.py, and session_bot_mailbox.py.
- The gateway configuration in ~/.hermes/config.yaml shows 'media_delivery_allow_dirs' is empty and 'message_timestamps' is disabled.
- No explicit SMTP or sendmail matches were returned in the initial grep snippet provided in the output.

## Concepts
- message delivery
- gateway configuration
- email adapters
- SMTP

## Files
- `~/.hermes/hermes-agent/gateway/delivery.py`
- `~/.hermes/hermes-agent/gateway/run_adapters.py`
- `~/.hermes/hermes-agent/gateway/run_adapters_recovery.py`
- `~/.hermes/hermes-agent/gateway/session_bot_mailbox.py`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
