---
type: discovery
title: Available skills listed via skills_list tool
description: Post-tool-call output showing 13+ registered skills with descriptions
resource: agentmemory://observation/obs_mtr46bvu_c40bc6a6a79a
tags: ["skills_list", "Cloudflare Agents SDK", "Cloudflare Durable Objects", "cloudflare-one Zero Trust", "computer-use desktop automation", "skill registry discovery", "discovery"]
timestamp: 2026-09-07T10:44:58.404610+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate available agent skills. The response returned a list of specialized capabilities spanning Cloudflare development (agents-sdk, cloudflare, durable-objects, cloudflare-email-service, cloudflare-one), desktop automation (computer-use), 3D printing (gcode-resume), QA (dogfood), and internal tooling (hermes-slash-command-dispatch). The output was truncated, indicating more skills exist than were displayed. This matters for understanding which specialized skills can be loaded for specific task domains.

## Facts
- skills_list returned success: true with a skills array containing name, description, and category fields
- agents-sdk skill covers Cloudflare Workers Agents SDK: Agent class, state management, callable RPC, Workflows, durable execution, queues, retries, observability, React hooks
- cloudflare skill covers Workers, Pages, KV, D1, R2, Workers AI, Vectorize, Agents SDK, Flagship, Tunnel, Spectrum, WAF, DDoS, Terraform, Pulumi
- cloudflare-email-service covers Email Sending, Email Routing, SPF/DKIM/DMARC, wrangler email setup, MCP email tools
- cloudflare-one covers Zero Trust/SASE: Access, Gateway, WARP, Tunnel, Cloudflare WAN, DLP, CASB, device posture, identity
- cloudflare-one-migrations covers migrations from Zscaler ZIA/ZPA, Palo Alto, legacy VPN, SWG, SASE stacks to Cloudflare One
- computer-use enables background desktop control: clicking, typing, scrolling, dragging on macOS/Windows/Linux
- durable-objects skill covers Cloudflare Durable Objects: stateful coordination, RPC, SQLite storage, alarms, WebSockets, Vitest testing
- gcode-resume skill resumes failed 3D prints from G-code at a given Z height (PrusaSlicer / Prusa XL)
- hermes-slash-command-dispatch fixes Hermes slash command empty-arg dispatch and missing autocomplete popover issues
- Output was truncated after name-assistant skill; additional skills exist beyond what was shown

## Concepts
- skills_list
- Cloudflare Agents SDK
- Cloudflare Durable Objects
- cloudflare-one Zero Trust
- computer-use desktop automation
- skill registry discovery

_Importance: 2 · Confidence: 1_
