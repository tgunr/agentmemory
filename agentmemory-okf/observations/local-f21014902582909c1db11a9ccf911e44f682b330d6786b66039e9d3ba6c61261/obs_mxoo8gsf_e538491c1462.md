---
type: discovery
title: Discover browser_vault tool
description: Searching for tools related to vault credentials
resource: agentmemory://observation/obs_mxoo8gsf_e538491c1462
tags: ["browser vault", "credential management", "plugin tool", "automated form filling", "discovery"]
timestamp: 2026-12-15T12:22:01.215525+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

The agent searched for credential management tools and discovered the `browser_vault` plugin. This tool allows for listing and filling saved logins, cards, and addresses directly in the current browser session without exposing secrets to the LLM.

## Facts
- Search for "browser vault credentials" returned the tool `browser_vault`.
- `browser_vault` is a plugin-based tool from the browser source.
- Capabilities include: `list` (saved logins, cards, addresses), `fill` (automates entry on current page), and `save_login`.
- Security constraint: Secrets never enter the conversation and `fill` requires page origin matching.

## Concepts
- browser vault
- credential management
- plugin tool
- automated form filling

_Importance: 5 · Confidence: 1_
