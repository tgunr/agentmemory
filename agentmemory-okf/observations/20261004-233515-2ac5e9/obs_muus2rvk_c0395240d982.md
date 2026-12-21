---
type: Observation
title: agentmemory-hermes-integration skill patched with multi-profile gotcha details
description: skill_manage patch operation on 2026-10-05
resource: agentmemory://observation/obs_muus2rvk_c0395240d982
tags: ["Hermes plugin management", "agentmemory_observer", "multi-profile configuration", "plugins.enabled", "observation"]
timestamp: 2026-10-05T04:57:04.157664+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The agentmemory-hermes-integration skill was patched to expand documentation on multi-profile plugin loading behavior. The update clarifies that 8 agentmemory_observer copies exist across profile and top-level plugin directories, explains the dual requirement of plugin dir plus plugins.enabled membership, details md5-verified copy variants with their respective fixes, and provides a functional verification procedure using importlib and HTTP endpoints.

## Facts
- 8 agentmemory_observer copies exist across ~/.hermes/plugins and ~/.hermes/profiles/<name>/plugins (reduced from 10)
- Active profile's plugins dir determines which copy loads; top-level copy only backs default profile when no profile copy exists
- Profile requires both plugin directory and plugins.enabled membership; fix via hermes -p <name> plugins enable agentmemory_observer
- default/cc/ollama/systems copies (md5 34aecc03dbb018ce10383352f0d1af2c) include both _get_secret() .env fallback and _resolve_hermes_state_db; ai and top-level copies lack db-resolution fix
- designer and worker profiles now have the plugin, verified 2026-10-05 with live HTTP 201 on_post_tool_call
- Verification procedure uses importlib.util.spec_from_file_location with env -u AGENTMEMORY_SECRET, then _ensure_session_started, on_post_tool_call, GET /agentmemory/observations?sessionId=<sid>, and POST /agentmemory/session/end

## Concepts
- Hermes plugin management
- agentmemory_observer
- multi-profile configuration
- plugins.enabled

_Importance: 5 · Confidence: 1_
