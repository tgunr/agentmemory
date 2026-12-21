---
type: discovery
title: Cloudflare DNS records edit tool schema retrieved
description: Describing mcp__cloudflare__dns_records_edit via tool_describe
resource: agentmemory://observation/obs_mxma5t8t_8e588b4774cb
tags: ["Cloudflare DNS API", "DNS record editing", "PATCH /zones/{zone_id}/dns_records/{dns_record_id}", "Cloudflare MCP tool", "discovery"]
timestamp: 2026-12-13T20:12:30.413856+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 4
confidence: 1
---
# Summary

The agent invoked tool_describe to retrieve the full schema for the Cloudflare DNS records edit MCP tool. This reveals the PATCH endpoint for updating existing DNS records, required path and body parameters, supported record types, and key constraints such as Punycode encoding and record type coexistence rules.

## Facts
- Tool name: mcp__cloudflare__dns_records_edit
- HTTP method: PATCH /zones/{zone_id}/dns_records/{dns_record_id}
- Required path parameters: zone_id, dns_record_id
- Required body parameter: body; optional query parameter include_shadow_metadata (default false)
- Supports record types including A, AAAA, CAA, CERT, and others (output truncated)
- Domain names are always represented in Punycode
- A/AAAA records cannot exist on the same name as CNAME records; NS records cannot coexist with other record types
- Call duration: 692ms, status: ok, no error

## Concepts
- Cloudflare DNS API
- DNS record editing
- PATCH /zones/{zone_id}/dns_records/{dns_record_id}
- Cloudflare MCP tool

_Importance: 4 · Confidence: 1_
