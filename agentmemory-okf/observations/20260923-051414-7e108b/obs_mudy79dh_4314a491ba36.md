---
type: CommandRun
title: Kilo Code documentation URLs all return 404
description: Terminal curl + python3 text extraction attempt failed on all endpoints
resource: agentmemory://observation/obs_mudy79dh_4314a491ba36
tags: ["HTTP 404", "documentation fetching", "curl", "llms.txt", "Kilo Code documentation", "commandrun"]
timestamp: 2026-09-23T10:16:26.160179+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

Attempted to fetch four Kilo Code documentation pages related to model selection and model requests, but all returned 404 errors. The security scan flagged the curl-to-python3 pipe as high risk, but the command was auto-approved. The 404 responses indicate these documentation paths do not exist or have moved.

## Facts
- Four Kilo Code docs URLs were fetched: /docs/features/model-selection, /docs/features/models, /docs/getting-started/model-selection, /docs/features/model-requests
- All four URLs returned HTTP 404 with "Page Not Found" content
- 404 pages suggest browsing the documentation index or fetching llms.txt for a full page listing
- Command was flagged by security scan as HIGH risk for piping curl output directly to python3 interpreter
- Command was auto-approved by smart approval despite security flag
- Exit code was 0, no error returned

## Concepts
- HTTP 404
- documentation fetching
- curl
- llms.txt
- Kilo Code documentation

## Files
- `/dev/null`

_Importance: 2 · Confidence: 1_
