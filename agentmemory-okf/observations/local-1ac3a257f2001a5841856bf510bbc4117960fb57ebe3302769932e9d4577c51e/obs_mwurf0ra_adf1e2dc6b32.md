---
type: FileRead
title: Loaded api-key-testing skill for verifying API keys and probing endpoints
description: skill_view returned the full api-key-testing skill (v1.0.0, Hermes Agent)
resource: agentmemory://observation/obs_mwurf0ra_adf1e2dc6b32
tags: ["API key verification", "endpoint probing", "curl", "auth style sweep", "error shape diagnosis", "credentials", "shell variable persistence", "skill_view", "fileread"]
timestamp: 2026-11-24T13:58:00.598896+00:00
source: agentmemory
session_id: local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e
importance: 5
confidence: 1
---
# Summary

A skill_view call loaded the api-key-testing skill, which documents a standard procedure for verifying vendor API keys, discovering undocumented endpoints, and diagnosing auth failures from response error shapes. Key takeaway: never conclude a key is revoked or scope-limited until you have proven the key actually reached the server, since non-persistent shell variables produce misleading 403s. The skill also provides an error-shape lookup table mapping 401/403/404 responses to their real causes.

## Facts
- skill_view call for "api-key-testing" succeeded (duration 95ms, no error)
- Skill description: "Verify vendor API keys; probe unknown API endpoints."
- Tags: API, credentials, curl, probing, diagnosis; no related_skills listed
- Standard flow: locate the key (Apple Notes *_API_KEY → ~/.hermes/.env → rc files → Keychain) → sanity-check own command → endpoint discovery → auth-style sweep → read error shapes
- Shell vars do not persist across terminal calls; verify with `printf '%s' "$KEY" | wc -c` because an empty $KEY yields a 403 identical to an invalid key
- Endpoint discovery: download SDK/pydocs HTML with curl, grep -io -E '(list|get|create)_[a-z_]+', then convert snake_case to the vendor URL convention (often camelCase)
- Auth-style sweep variants: header forms apiKey:, Authorization: Bearer, X-Api-Key, api-key; query param; POST JSON body
- Error-shape table: 404 + HTML marketing page = wrong base path; 401 JSON authentication_error = key rejected by this host (keys can be endpoint-scoped, try alternate/branded host); 404 JSON "Action X not found" = base path right, action name wrong; 403 Invalid HTTP Method = action exists, wrong verb; 403 "Invalid API Key" on some actions = first re-verify the key is in the request, then suspect restricted/revoked scope
- A GET /v1/models "200" that actually serves a marketing page is NOT an auth pass
- Vendor-specific notes live in the skill's references/ directory; see also hermes-secrets and shell-command-patterns skills

## Concepts
- API key verification
- endpoint probing
- curl
- auth style sweep
- error shape diagnosis
- credentials
- shell variable persistence
- skill_view

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
