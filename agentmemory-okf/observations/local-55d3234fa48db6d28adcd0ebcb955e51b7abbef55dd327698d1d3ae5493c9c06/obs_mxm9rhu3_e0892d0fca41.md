---
type: discovery
title: Cloudflare DNS record tool schema retrieved
description: Tool description lookup for mcp__cloudflare__dns_records_get from Cloudflare MCP server
resource: agentmemory://observation/obs_mxm9rhu3_e0892d0fca41
tags: ["Cloudflare DNS", "MCP tool schema", "DNS record retrieval", "REST API endpoint", "shadow metadata", "discovery"]
timestamp: 2026-12-13T20:01:22.443349+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 2
confidence: 1
---
# Summary

The agent used tool_describe to inspect the schema of the Cloudflare DNS record retrieval tool before calling it. The schema confirms the tool maps to a Cloudflare API GET request requiring a zone ID and DNS record ID, with an optional shadow metadata flag. This capability check is routine setup for subsequent DNS lookups.

## Facts
- Tool name is mcp__cloudflare__dns_records_get, part of the Cloudflare MCP toolset
- Endpoint is GET /zones/{zone_id}/dns_records/{dns_record_id}, retrieving details for a specific DNS record in a zone
- Required path parameters: zone_id (string) and dns_record_id (string), both required
- Optional query parameter include_shadow_metadata (boolean, default false) includes shadow metadata in the meta field of the response
- Tool call succeeded with status ok and no error message, duration ~1293ms

## Concepts
- Cloudflare DNS
- MCP tool schema
- DNS record retrieval
- REST API endpoint
- shadow metadata

_Importance: 2 · Confidence: 1_
