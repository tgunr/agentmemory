---
type: discovery
title: List available agent skills and capabilities
description: skills_list returned a registry of available skills with descriptions
resource: agentmemory://observation/obs_mu1f6ajr_03bd5707e3bf
tags: ["skills registry", "Cloudflare Workers", "Agents SDK", "Durable Objects", "Cloudflare Email Service", "Cloudflare One Zero Trust", "API key testing", "computer use automation", "discovery"]
timestamp: 2026-09-14T15:50:34.199274+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 1
confidence: 1
---
# Summary

The agent queried the skills registry and received a catalog of available skills spanning Cloudflare platform development, agent frameworks, desktop automation, API testing, QA, DIY guidance, and 3D-print resume workflows. This matters because the skills encode specialized operational guidance and trigger conditions that should be loaded for relevant future tasks. The output was truncated, so the registry may contain additional skills beyond those shown.

## Facts
- skills_list succeeded and returned multiple skill entries with names and descriptions.
- agentmemory-hermes-integration requires native plugins to load AGENTMEMORY_SECRET from ~/.agentmemory/.env as a fallback when the env var is missing, avoiding 401 Unauthorized errors.
- agents-sdk covers building AI agents on Cloudflare Workers with the Agents SDK, including Agent class, state management, callable RPC, Workflows, durable execution, queues, retries, observability, and React hooks; load it for stateful agents, durable workflows, real-time WebSocket apps, scheduled tasks, MCP servers, chat applications, voice agents, or browser automation.
- cloudflare covers Workers, Pages, storage (KV, D1, R2), AI (Workers AI, Vectorize, Agents SDK), Flagship feature flags, Tunnel and Spectrum, WAF and DDoS protection, and infrastructure-as-code with Terraform or Pulumi; it biases toward Cloudflare docs over pre-trained knowledge.
- cloudflare-email-service covers sending and receiving transactional email via Cloudflare Email Service (Email Sending and Email Routing), including Workers bindings, REST API, Agents SDK email handling, deliverability (SPF, DKIM, DMARC), wrangler email setup, and MCP email tools.
- cloudflare-one covers Zero Trust and SASE across Access, Gateway, WARP, Tunnel, Cloudflare WAN, DLP, CASB, device posture, and identity, with retrieval-first guidance from current docs and API schemas.
- cloudflare-one-migrations plans migrations from Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, or SASE stacks, including policy mapping, rollout plans, and parity/gap analysis.
- durable-objects covers Cloudflare Durable Objects for stateful coordination, RPC methods, SQLite storage, alarms, WebSockets, Workers integration, wrangler config, and Vitest testing.
- computer-use drives the user's desktop in the background without stealing cursor, keyboard focus, or virtual desktops/Spaces; it is cross-platform for macOS, Windows, and Linux and works with any tool-capable model.
- api-key-testing verifies vendor API keys and probes unknown API endpoints.
- dogfood performs exploratory QA of web apps to find bugs, evidence, and reports.
- diy is a DIY project assistant providing detailed guidance, programming support, and personalized customization.
- gcode-resume resumes a failed 3D print from a G-code file at a given Z height for PrusaSlicer or Prusa XL by cutting startup and probing and keeping layers above --start.
- hermes-slash-command-dispatch addresses fixing Hermes slash commands, including empty-arg dispatch bugs and commands that run but are missing [truncated].
- The skills_list output was truncated after the hermes-slash-command-dispatch entry.

## Concepts
- skills registry
- Cloudflare Workers
- Agents SDK
- Durable Objects
- Cloudflare Email Service
- Cloudflare One Zero Trust
- API key testing
- computer use automation
- web app QA
- 3D printing G-code resume
- Hermes slash commands

_Importance: 1 · Confidence: 1_
