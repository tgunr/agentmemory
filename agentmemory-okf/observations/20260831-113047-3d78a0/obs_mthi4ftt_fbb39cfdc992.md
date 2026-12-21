---
type: discovery
title: Extracted abacus client API signatures from HTML docs
description: Parsed /tmp/abacus_client.html to find list_deployment_conversations signature and all list_* methods
resource: agentmemory://observation/obs_mthi4ftt_fbb39cfdc992
tags: ["API client method discovery", "HTML documentation parsing", "list_deployment_conversations", "discovery"]
timestamp: 2026-08-31T17:17:43.067720+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A Python one-off script read /tmp/abacus_client.html, stripped HTML tags and entities, and printed the list_deployment_conversations method signature plus a sorted set of all list_* methods. This reveals the Abacus client API surface for conversation listing and related resource enumeration, useful for understanding available client methods without code changes.

## Facts
- list_deployment_conversations signature: (deployment_id=None, external_application_id=None, conversation_type=None, fetch_last_llm_info=False, limit=None, search=None, include_org_level_conversations=False)
- list_deployment_conversations lists all conversations for the given deployment and current user
- 75 list_* methods found, including list_deployments, list_llm_apps, list_models, list_conversations-related methods
- Source HTML file: /tmp/abacus_client.html
- Extraction used regex tag stripping, html.unescape, and whitespace collapse

## Concepts
- API client method discovery
- HTML documentation parsing
- list_deployment_conversations

## Files
- `/tmp/abacus_client.html`

_Importance: 5 · Confidence: 1_
