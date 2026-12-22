---
type: discovery
title: Available AI coding agent skills enumerated
description: skills_list tool returned the registered skill inventory
resource: agentmemory://observation/obs_mtnb5xqm_a4cbd8557021
tags: ["AI agents", "Cloudflare Workers", "Durable Objects", "Cloudflare platform", "Zero Trust / SASE", "desktop automation", "skill inventory", "discovery"]
timestamp: 2026-09-04T18:49:32.680507+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with no input and returned the full inventory of available agent skills. The list is dominated by Cloudflare-related capabilities (Agents SDK, Durable Objects, Email Service, Cloudflare One, migrations) alongside general-purpose skills like computer-use, DIY, dogfood QA, and G-code resume. This establishes the current skill context for the coding agent.

## Facts
- skills_list returned success: true with a list of 13+ skills
- agents-sdk: Build AI agents on Cloudflare Workers (Agent class, state, RPC, Workflows, queues, observability, React hooks)
- cloudflare: Comprehensive Cloudflare platform skill (Workers, Pages, KV, D1, R2, Workers AI, Vectorize, Flagship, Tunnel, WAF, Terraform, Pulumi)
- cloudflare-email-service: Transactional email sending/routing via Workers binding or REST API, SPF/DKIM/DMARC, wrangler email setup
- cloudflare-one: Zero Trust and SASE (Access, Gateway, WARP, Tunnel, WAN, DLP, CASB, device posture, identity)
- cloudflare-one-migrations: Migrations from Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, or SASE stacks to Cloudflare One
- computer-use: Background desktop automation (click, type, scroll, drag) on macOS/Windows/Linux
- durable-objects: Cloudflare Durable Objects (RPC, SQLite, alarms, WebSockets, Workers integration, wrangler, Vitest)
- gcode-resume: Resume failed 3D prints from G-code at Z height (PrusaSlicer/Prusa XL)
- hermes-slash-command-dispatch: Fix Hermes slash command empty-arg bugs and missing autocomplete registration
- Output was truncated after name-assistant skill

## Concepts
- AI agents
- Cloudflare Workers
- Durable Objects
- Cloudflare platform
- Zero Trust / SASE
- desktop automation
- skill inventory

_Importance: 2 · Confidence: 1_
