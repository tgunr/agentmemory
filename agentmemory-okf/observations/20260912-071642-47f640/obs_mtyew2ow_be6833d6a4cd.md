---
type: Observation
title: Listed available agent skills registry
description: skills_list returned success with a set of installed skills and usage guidance
resource: agentmemory://observation/obs_mtyew2ow_be6833d6a4cd
tags: ["skills registry", "Cloudflare Workers", "Cloudflare Agents SDK", "Cloudflare Durable Objects", "Cloudflare Email Service", "Cloudflare One Zero Trust", "API key validation", "desktop automation", "observation"]
timestamp: 2026-09-12T13:19:18.940614+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The skills_list tool returned a success response containing a registry of installed skills and their usage descriptions. This establishes which specialized skills are available for future tasks, especially Cloudflare platform work, agent memory configuration, desktop automation, and API key validation. The agent should consult these skills when the corresponding tasks arise rather than relying only on pre-trained knowledge.

## Facts
- skills_list succeeded and returned a registry of available skills with names, descriptions, and categories.
- agentmemory-hermes-integration requires native plugins to load AGENTMEMORY_SECRET from ~/.agentmemory/.env as a fallback when the environment variable is missing, preventing 401 Unauthorized errors.
- Cloudflare-related skills include cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, durable-objects, and agents-sdk; these bias toward retrieving current Cloudflare docs over pre-trained knowledge.
- agents-sdk covers Cloudflare Workers Agents SDK features including Agent class, state management, callable RPC, Workflows, durable execution, queues, retries, observability, and React hooks.
- durable-objects covers stateful coordination such as chat rooms, multiplayer games, booking systems, RPC methods, SQLite storage, alarms, WebSockets, Workers integration, wrangler config, and Vitest testing.
- cloudflare-email-service covers Cloudflare Email Sending and Email Routing, Workers bindings or REST API, email routing, Agents SDK email handling, deliverability, SPF/DKIM/DMARC, wrangler email setup, and MCP email tools.
- computer-use drives the user's desktop in the background without stealing cursor, keyboard focus, or virtual desktops/Spaces; supports macOS, Windows, and Linux and should load whenever the computer_use tool is available.
- api-key-testing verifies vendor API keys and probes unknown API endpoints.
- dogfood performs exploratory QA of web apps to find bugs, evidence, and reports; gcode-resume resumes failed 3D prints from G-code at a given Z height for PrusaSlicer or Prusa XL, cutting startup and probing while keeping layers above the start value.
- hermes-slash-command-dispatch addresses Hermes slash command issues including empty-argument dispatch bugs and commands that run but are missing functionality, though the returned description was truncated.

## Concepts
- skills registry
- Cloudflare Workers
- Cloudflare Agents SDK
- Cloudflare Durable Objects
- Cloudflare Email Service
- Cloudflare One Zero Trust
- API key validation
- desktop automation
- G-code resume 3D printing
- Hermes slash commands

_Importance: 2 · Confidence: 1_
