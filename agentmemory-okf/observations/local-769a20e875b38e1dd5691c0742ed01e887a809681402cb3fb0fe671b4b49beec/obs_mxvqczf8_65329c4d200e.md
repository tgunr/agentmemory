---
type: Search
title: Skill installation search for Clawhub Hermes
description: Tool search returned partial matches but no exact clawhub+hermes skill install tool
resource: agentmemory://observation/obs_mxvqczf8_65329c4d200e
tags: ["skill registry installation", "Clawhub Hermes", "MCP connectors", "search"]
timestamp: 2026-12-20T10:55:54.450486+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

A tool search was conducted to find how to install skills from the Clawhub Hermes registry. The search returned 273 total results with several partial matches across ComfyUI nodes, catalog management, and cronjob tools, but no tool specifically supporting clawhub+hermes skill installation was found. This indicates the capability may not exist in the current tool set or requires a different approach.

## Facts
- Search queries: "install skill clawhub hermes", "hermes skills install from registry", "skill download remote registry"
- Total available results: 273
- No exact match found for clawhub+hermes skill installation; best partial match was mcp__comfyui__generate_node_skill missing both clawhub and hermes
- manage_catalog matched with tier partial, missing clawhub; cronjob_manage matched partial missing clawhub and install
- Strong matches included connectors__peopledatalabs__ENRICH_SKILL_DATA, connectors__box__UPDATE_ALL_BOX_SKILL_CARDS_ON_FILE, connectors__customerio_mcp__CIO_SKILLS_READ
- Tools returned include connector descriptions with required parameters but none specifically for installing Clawhub/Hermes skills from a remote registry

## Concepts
- skill registry installation
- Clawhub Hermes
- MCP connectors

_Importance: 3 · Confidence: 1_
