---
type: FileRead
title: Viewed hermes-agent webhook skill documentation
description: skill_view tool retrieved references/webhooks.md content
resource: agentmemory://observation/obs_mxuaxpim_1ad4fa49ae8f
tags: ["Webhook subscriptions", "Hermes agent", "HMAC secret configuration", "Dot notation payload templating", "CLI gateway management", "fileread"]
timestamp: 2026-12-19T10:56:21.358091+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The agent read the hermes-agent skill documentation from references/webhooks.md using the skill_view tool. The document explains how to configure and manage webhook subscriptions that allow external services to trigger Hermes agent runs via HTTP POST, including setup options, CLI commands, prompt templating with dot notation, and integration examples for GitHub and Stripe.

## Facts
- Tool: skill_view, skill name: hermes-agent, file: references/webhooks.md
- Documentation covers webhook subscriptions setup via CLI, config file (~/.hermes/config.yaml), or environment variables (~/.hermes/.env)
- Default webhook port is 8644; gateway started with `hermes gateway run`; health check at http://localhost:8644/health
- CLI commands: hermes webhook subscribe/list/remove/test with options for events, prompts, skills, delivery targets, and custom secrets
- Prompt templates support dot notation (e.g., {issue.title}, {pull_request.user.login}, {data.object.amount}, {sensor.temperature})
- Common patterns documented: GitHub new issues, GitHub PR reviews, Stripe payment events
- Secret value in env example was redacted as WEBHOOK_[REDACTED_SECRET]

## Concepts
- Webhook subscriptions
- Hermes agent
- HMAC secret configuration
- Dot notation payload templating
- CLI gateway management

## Files
- `references/webhooks.md`

_Importance: 3 · Confidence: 1_
