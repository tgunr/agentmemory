---
type: discovery
title: Skill Discovery: api-access
description: Overview of third-party API integration and authentication protocols
resource: agentmemory://observation/obs_mudyjvhl_4d08579d82f9
tags: ["API authentication", "credential management", "error handling", "third-party integration", "discovery"]
timestamp: 2026-09-23T10:26:14.693738+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'api-access' skill which serves as a central reference for interacting with third-party providers. It outlines debugging workflows for API authentication and credential discovery.

## Facts
- The skill provides guidelines for verifying third-party API endpoints, authentication styles, and error interpretation.
- Credentials are often found in Apple Notes, ~/.hermes/.env, or shell rc files.
- An HTML 404 error often indicates a wrong base path (marketing site) rather than an API outage.
- A JSON 403 error indicates the path is correct but authentication has failed.
- Abacus.AI is a verified provider with base URL https://api.abacus.ai/api/v1/ and uses an 'apiKey' header.

## Concepts
- API authentication
- credential management
- error handling
- third-party integration

## Files
- `/Users/davec/.hermes/skills/integrations/api-access/SKILL.md`
- `references/abacus-ai.md`

_Importance: 5 · Confidence: 1_
