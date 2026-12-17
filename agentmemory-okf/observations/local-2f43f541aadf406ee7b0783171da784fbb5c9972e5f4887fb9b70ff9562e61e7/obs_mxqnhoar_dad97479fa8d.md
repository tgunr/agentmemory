---
type: FileRead
title: Read voip.ms credentials documentation
description: Documentation regarding voip.ms environment variables and API usage
resource: agentmemory://observation/obs_mxqnhoar_dad97479fa8d
tags: ["environment variables", "REST API", "credential management", "voip.ms API", "fileread"]
timestamp: 2026-12-16T21:36:43.587829+00:00
source: agentmemory
session_id: local-2f43f541aadf406ee7b0783171da784fbb5c9972e5f4887fb9b70ff9562e61e7
importance: 5
confidence: 1
---
# Summary

The file README.md was read to identify the location and structure of voip.ms credentials. It provides instructions for sourcing the environment variables and specific requirements for interacting with the voip.ms REST API.

## Facts
- Credentials are stored in ~/.hermes/secrets/voipms.env
- Required env vars: VOIPMS_USERNAME, VOIPMS_PASSWORD, VOIPMS_API_PASSWORD, VOIPMS_API_TOKEN, VOIPMS_DID_NUMBER, VOIPMS_API_USERNAME
- REST API endpoint is https://voip.ms/api/v1/rest.php
- API requires User-Agent: Mozilla/5.0 to avoid HTTP 403 errors
- Invalid credentials return HTTP 200 with status "invalid_credentials"

## Concepts
- environment variables
- REST API
- credential management
- voip.ms API

## Files
- `/Users/davec/.hermes/secrets/README.md`

_Importance: 5 · Confidence: 1_
