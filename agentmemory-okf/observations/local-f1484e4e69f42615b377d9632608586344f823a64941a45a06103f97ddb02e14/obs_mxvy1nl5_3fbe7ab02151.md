---
type: Error
title: agentmemory export endpoint returned 405 on GET
description: GET request to /agentmemory/export failed; endpoint likely requires POST
resource: agentmemory://observation/obs_mxvy1nl5_3fbe7ab02151
tags: ["HTTP 405 Method Not Allowed", "agentmemory export API", "error"]
timestamp: 2026-12-20T14:31:02.822292+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A test export request to the local agentmemory service failed with 405 because the request used GET. The response body was empty, so parsing it as JSON failed. The export endpoint likely expects a different HTTP method (probably POST).

## Facts
- Requested http://127.0.0.1:3111/agentmemory/export?maxSessions=1&offset=0 with Authorization Bearer token from ~/.agentmemory/.env
- HTTP response status was 405 Method Not Allowed with 0 bytes downloaded
- Empty response caused json.load to raise JSONDecodeError on /tmp/exp1.json
- Endpoint may require POST instead of GET

## Concepts
- HTTP 405 Method Not Allowed
- agentmemory export API

## Files
- `/tmp/exp1.json`

_Importance: 4 · Confidence: 1_
