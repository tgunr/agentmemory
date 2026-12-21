---
type: FileRead
title: Loaded api-access skill: provider endpoints, auth styles, key testing
description: Hermes skill integrations/api-access/SKILL.md viewed successfully
resource: agentmemory://observation/obs_mthh6j8p_6ad84c4a9047
tags: ["api-access skill", "third-party API endpoints", "auth header styles", "API key testing", "credential storage locations", "error-shape interpretation", "provider references", "Apple Notes API keys", "fileread"]
timestamp: 2026-08-31T16:51:21.189529+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The agent loaded the api-access Hermes skill, which defines a class-level umbrella for third-party API access from this Mac: verified base URLs, auth header styles, error-shape interpretation, and local credential storage locations. It establishes a repeatable key-testing workflow (find credential, confirm base path, try documented auth style then variants) and records Abacus.AI as the only empirically verified provider so far. This context guides subsequent provider key verification work and cross-references the hermes-secrets skill.

## Facts
- Skill name: api-access, version 1.0.0, author Hermes Agent, license MIT
- Path: /Users/davec/.hermes/skills/integrations/api-access/SKILL.md (skill_dir /Users/davec/.hermes/skills/integrations/api-access)
- Tags: api, credentials, providers, auth, testing; linked reference file: references/abacus-ai.md
- Readiness status: available; no required environment variables or missing credential files
- Umbrella skill pattern: one references/<provider>.md per verified provider rather than one skill per provider
- Workflow step 1: locate credential via Apple Notes (notes named *_API_KEY), ~/.hermes/.env (+ profiles/*/.env), or shell rc files
- Keychain "<App> Safe Storage" entries are Electron cookie-encryption keys, NOT API keys (see hermes-secrets skill)
- Confirm base path before judging a key: wrong path often returns HTML 404 (marketing site); JSON 403 means path is right and auth is failing
- Auth testing order: documented auth style first, then variants (Bearer, query param, alternate headers); record which variants are rejected
- Single-user Mac: reading local secrets is fine; mask only when sending to a shared remote
- Verified provider: Abacus.AI — base https://api.abacus.ai/api/v1/, apiKey header; 404-HTML = wrong path, 403-JSON "Invalid API Key" = bad key
- Pitfalls: don't infer API outage from HTML 404; 403 JSON shape may mean wrong header style, not invalid key; Notes-stored keys go stale and may need regeneration

## Concepts
- api-access skill
- third-party API endpoints
- auth header styles
- API key testing
- credential storage locations
- error-shape interpretation
- provider references
- Apple Notes API keys
- hermes-secrets

## Files
- `/Users/davec/.hermes/skills/integrations/api-access/SKILL.md`
- `/Users/davec/.hermes/skills/integrations/api-access/references/abacus-ai.md`

_Importance: 4 · Confidence: 1_
