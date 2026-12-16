---
type: CommandRun
title: Test Hugging Face API Authentication
description: Verifying HF_TOKEN validity via curl
resource: agentmemory://observation/obs_mxozdh1k_c5963ce50181
tags: ["Hugging Face API", "Authentication failure", "environment variables", "HTTP 401", "commandrun"]
timestamp: 2026-12-15T17:33:50.600583+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user attempted to verify the Hugging Face authentication token stored in the local environment. The request returned a 401 Unauthorized error, indicating the token is either missing, expired, or invalid.

## Facts
- Command attempted to extract HF_TOKEN from ~/.hermes/.env
- API endpoint used: https://huggingface.co/api/whoami-v2
- Response received: HTTP 401 Unauthorized

## Concepts
- Hugging Face API
- Authentication failure
- environment variables
- HTTP 401

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
