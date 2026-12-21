---
type: CommandRun
title: Discovered facet API routes in agentmemory dist bundle
description: grep output from ~/MCP_Local/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mthl7lh9_e62d64706ea2
tags: ["HTTP API routing", "facet tagging and untagging", "auth middleware", "SDK function triggers", "commandrun"]
timestamp: 2026-08-31T18:44:09.207207+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the compiled agentmemory bundle for the "/agentmemory/facets" path and returned HTTP trigger registrations showing four facet-related endpoints: tag (POST), untag/remove (POST), get (GET), and stats (GET). The untag and stats functions enforce auth via checkAuth(req, secret) before delegating to mem:: backend functions through sdk.trigger. This reveals the surface area of the facet management API.

## Facts
- Command: grep -B5 -A25 '"/agentmemory/facets"' ~/MCP_Local/agentmemory/dist/index.mjs | head -60
- POST /agentmemory/facets maps to sdk function api::facet-tag
- POST /agentmemory/facets/remove maps to sdk function api::facet-untag with checkAuth
- GET /agentmemory/facets maps to sdk function api::facet-get
- GET /agentmemory/facets/stats maps to sdk function api::facet-stats with checkAuth
- Exit code 0, no errors

## Concepts
- HTTP API routing
- facet tagging and untagging
- auth middleware
- SDK function triggers

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_
