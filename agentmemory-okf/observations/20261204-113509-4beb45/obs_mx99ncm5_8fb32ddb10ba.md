---
type: discovery
title: Skill Discovery: Model Access Delegation
description: Retrieved documentation for sharing LLM capabilities
resource: agentmemory://observation/obs_mx99ncm5_8fb32ddb10ba
tags: ["model access delegation", "credential management", "proxy-based tokenization", "LiteLLM virtual keys", "agent access control", "discovery"]
timestamp: 2026-12-04T17:37:08.765807+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The agent queried the 'skill_view' tool to understand the 'model-access-delegation' skill. This provides a strategic framework for sharing LLM resources with others while maintaining security and cost controls.

## Facts
- The skill 'model-access-delegation' outlines how to share paid model access without handing over primary account keys.
- Delegation is split into two distinct decisions: Model access (credentials/endpoints) and Agent access (tools/files/memory).
- Recommended delegation shapes: 1. Custom proxy with revocable tokens (e.g., Cloudflare Worker or LiteLLM), 2. Provider org/team seats, 3. Provider free tiers.
- Warning against sharing raw API keys due to lack of granular revocation and device backup risks.

## Concepts
- model access delegation
- credential management
- proxy-based tokenization
- LiteLLM virtual keys
- agent access control

## Files
- `templates/cloudflare-proxy-worker.js`

_Importance: 5 · Confidence: 1_
