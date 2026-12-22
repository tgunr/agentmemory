---
type: CommandRun
title: Checked Hermes gateway config and TCP port 8642
description: Terminal diagnostic on /Users/davec/.hermes configuration and environment file
resource: agentmemory://observation/obs_mxvugwgr_93fe83d477b8
tags: ["Hermes configuration", "gateway port listener check", "lsof TCP inspection", "environment-variable API references", "YAML config gateway settings", "commandrun"]
timestamp: 2026-12-20T12:50:55.705212+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic checked whether anything listens on TCP port 8642 and inspected the Hermes config and env file locations. No listener was reported for port 8642, while the config exists with gateway timing settings, mostly empty api_key fields, and provider gateway endpoints that reference environment variables. This helps determine whether a gateway service is running and how credentials are configured.

## Facts
- The lsof -nP -iTCP:8642 -sTCP:LISTEN check produced no listener output, so no process was found listening on TCP port 8642 at that time.
- /Users/davec/.hermes/.env and /Users/davec/.hermes/config.yaml both exist.
- config.yaml contains gateway timing settings: gateway_auto_continue_freshness 3600, gateway_notify_interval 180, gateway_timeout 1800, and gateway_timeout_warning 900.
- Multiple api_key entries are empty in config.yaml, including lines 39, 62, 79, 85, 95, 106, and 222.
- Provider credentials are referenced through environment variables such as OPENAI_API_KEY, OPENROUTER_API_KEY, XAI_API_KEY, KILOCODE_API_KEY, and SUBQ_API_KEY; other env placeholders include REDMINE_API_KEY and GEMINI_API_KEY.
- use_gateway is false at line 142 but true at lines 1112, 1203, and 1229, and dispatch_in_gateway is true at line 328.
- Kilo gateway entries use base_url or api https://api.kilo.ai/api/gateway, and portal_url is https://portal.nousresearch.com at line 194.

## Concepts
- Hermes configuration
- gateway port listener check
- lsof TCP inspection
- environment-variable API references
- YAML config gateway settings

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/.env`

_Importance: 3 · Confidence: 1_
