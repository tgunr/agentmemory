---
type: Search
title: Cloudflare DNS records MCP tools discovered via tool_search
description: Searched for "cloudflare dns records list" and found mcp-cloudflare DNS management tools
resource: agentmemory://observation/obs_mxm9r4zj_c35f7982019e
tags: ["cloudflare dns records", "mcp-cloudflare", "DNS record management", "scan/review workflow", "search"]
timestamp: 2026-12-13T20:01:05.791442+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

A search for "cloudflare dns records list" discovered five MCP Cloudflare DNS tools covering CRUD operations and an asynchronous scan/review workflow. These tools enable listing, getting, editing, deleting, and reviewing DNS records within a zone, with notable constraints around Punycode encoding and record-type coexistence rules.

## Facts
- tool_search for "cloudflare dns records list" returned 5 MCP tools from source "mcp-cloudflare"
- Tools: mcp__cloudflare__dns_records_delete (DELETE /zones/{zone_id}/dns_records/{dns_record_id}), mcp__cloudflare__dns_records_get (GET), mcp__cloudflare__dns_records_scanReview (POST /scan/review), mcp__cloudflare__dns_records_scanList (GET /scan/review), mcp__cloudflare__dns_records_edit (PATCH)
- scanReview permanently accepts or rejects scanned DNS records; scanList retrieves temporarily discovered records pending review
- edit constraints: A/AAAA and CNAME cannot share a name; NS cannot coexist with other record types; domain names use Punycode

## Concepts
- cloudflare dns records
- mcp-cloudflare
- DNS record management
- scan/review workflow

_Importance: 3 · Confidence: 1_
