---
type: Search
title: Search for GET-with-query 404 errors
description: Investigating API method requirements
resource: agentmemory://observation/obs_mxommyl9_9a7a4490e48a
tags: ["HTTP methods", "API design", "GET-with-query 404s", "POST request body pagination", "search"]
timestamp: 2026-12-15T11:37:18.237397+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The search identified critical documentation notes regarding API method usage. It confirms that api::export must use POST because GET requests with query parameters trigger 404 errors, and pagination must be handled via the request body.

## Facts
- Searching for "GET-with-query 404s" reveals that api::export requires a POST method instead of GET.
- Documentation indicates that using GET with query parameters for export results in 404 errors.
- Pagination data for export should be read from the request BODY rather than query parameters.

## Concepts
- HTTP methods
- API design
- GET-with-query 404s
- POST request body pagination

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/okf-export-invocation-stopped.md`

_Importance: 6 · Confidence: 1_
