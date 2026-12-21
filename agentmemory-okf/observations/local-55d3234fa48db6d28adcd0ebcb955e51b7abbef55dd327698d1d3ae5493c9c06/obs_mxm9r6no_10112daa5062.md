---
type: Search
title: Discovered Cloudflare DNS record MCP tools
description: tool_search query for listing Cloudflare zone DNS records
resource: agentmemory://observation/obs_mxm9r6no_10112daa5062
tags: ["Cloudflare DNS records", "MCP Cloudflare tools", "DNS record CRUD", "DNS scan review", "search"]
timestamp: 2026-12-13T20:01:07.956136+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 2
confidence: 1
---
# Summary

The agent searched the tool catalog to find how to list Cloudflare zone DNS records. The results showed CRUD and scan-review MCP tools but no obvious bulk list endpoint, suggesting a different query or a dedicated list tool may be needed.

## Facts
- Search query was "cloudflare dns_records list all zone"; 3417 tools available in the MCP catalog.
- Found mcp__cloudflare__dns_records_delete (DELETE /zones/{zone_id}/dns_records/{dns_record_id}), permanently removes a DNS record.
- Found mcp__cloudflare__dns_records_get (GET /zones/{zone_id}/dns_records/{dns_record_id}) for details of a specific record.
- Found mcp__cloudflare__dns_records_scanList (GET /zones/{zone_id}/dns_records/scan/review) for temporary records from an async scan, and dns_records_scanReview (POST same path) to accept or reject them.
- Found mcp__cloudflare__dns_records_edit (PATCH /zones/{zone_id}/dns_records/{dns_record_id}) to update a record; notes A/AAAA cannot coexist with CNAME on same name, NS cannot share a name, and domain names use Punycode.
- No direct "list all records" tool appeared in the first 5 results; only delete, get, scanList, scanReview, edit.

## Concepts
- Cloudflare DNS records
- MCP Cloudflare tools
- DNS record CRUD
- DNS scan review

_Importance: 2 · Confidence: 1_
