---
type: discovery
title: Probed Hermes gateway projects.tree RPC and enumerated 18 projects
description: Python WebSocket probe against local Hermes gateway on 127.0.0.1:54906
resource: agentmemory://observation/obs_muwfz4ev_c22a2f2a752d
tags: ["WebSocket JSON-RPC", "projects.tree RPC", "Hermes gateway", "project inventory", "session counts", "discovery"]
timestamp: 2026-10-06T08:53:50.740527+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

The agent ran an exploratory WebSocket probe against the local Hermes gateway to enumerate projects and their session counts via the projects.tree RPC. The result showed 18 projects, including a no-project workspace with 27 sessions and an auto-discovered /Volumes/davec project with 29 sessions. This confirms the gateway API schema and provides a full inventory of available projects.

## Facts
- Python script used websockets to connect to ws://127.0.0.1:54906/api/ws with a token read from /tmp/gw_token.txt, sending JSON-RPC method "projects.tree" with empty params and id "probe-2"; probe completed successfully in 0.2s.
- The RPC returned 18 projects total.
- Project list: __no_project__/Home (27 sessions), p_de24ddd0/WebSite (2), p_8da6b635/OpenWarp (4), p_f23c1670/designs (0), p_5f5b5733/TurboQuant (0), p_f0198f8a/Leveler (0), p_grokcc01/CarltonCrafted (0), p_grokar01/grok_archive (0), p_770c6748/DXF (5), p_23ec8d8b/CRS Swag (0), p_da6a8747/3D (1), p_aaea2288/Develop (0), p_4933fee3/personal_recipies (0), p_c7914135/personal_banking (0), p_4045d7fe/Hermes (0), p_b4b1cb2e/Home (29), p_7431349e/imgtagplus (6), /Volumes/davec/davec (auto=true, 29 sessions).
- Only two entries have session counts above zero besides the no-project area: /Volumes/davec/davec (auto=true, 29), __no_project__/Home (27), p_b4b1cb2e/Home (29), p_8da6b635/OpenWarp (4), p_770c6748/DXF (5), p_7431349e/imgtagplus (6), p_da6a8747/3D (1), p_de24ddd0/WebSite (2).

## Concepts
- WebSocket JSON-RPC
- projects.tree RPC
- Hermes gateway
- project inventory
- session counts

## Files
- `/tmp/gw_token.txt`

_Importance: 5 · Confidence: 1_
