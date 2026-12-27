---
type: Observation
title: Viewed api-access skill: provider API endpoints and auth testing
description: Hermes Agent skill v1.0.0 covering third-party API keys, auth styles, and provider reference docs
resource: agentmemory://observation/obs_mx90oho6_eeb62433cbc3
tags: ["API key testing", "auth header styles (Bearer, query param)", "dotenv parsing without sourcing", "provider SDK source inspection for endpoints", "HTML 404 vs JSON 403 diagnosis", "Kilo AI Gateway", "Abacus.AI API", "credential storage and masking", "observation"]
timestamp: 2026-12-04T13:26:05.430516+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

The agent viewed the api-access skill, a Hermes Agent reference for testing third-party API keys and interpreting provider auth errors. The skill supplies a general workflow (credential retrieval, base-path validation, auth variants, SDK source inspection) plus verified notes for Abacus.AI and Kilo AI Gateway. This is reusable guidance for future API integration and key-testing tasks.

## Facts
- Skill is named api-access, version 1.0.0, author Hermes Agent, MIT license; tags: api, credentials, providers, auth, testing.
- It is an umbrella skill: add one references/<provider>.md per provider once empirically verified, not one skill per provider.
- Credential discovery order: Apple Notes (notes named *_API_KEY), ~/.hermes/.env plus profiles/*/.env, and shell rc files; grep the value out of the dotenv file rather than sourcing it (e.g. grep -m1 '^NAME=' ~/.hermes/.env | cut -d= -f2-), because Hermes parses dotenv and sourcing runs non-shell lines as commands.
- Keychain entries named "<App> Safe Storage" are Electron cookie-encryption keys, not API keys; see the hermes-secrets skill for full detail.
- Confirm the base path before judging a key: an HTML 404 often means a wrong path hitting a marketing site, while a JSON 403 means the path is correct and auth is failing.
- Try the documented auth style first, then common variants (Bearer, query param, alternate headers), and record which variants a provider rejects.
- When docs omit billing or capability details, read the provider client source: git clone --depth 1 --filter=blob:none --sparse <sdk-repo>, git -C <sdk-repo> sparse-checkout set <package>, then grep the package for endpoint paths; this is how api/profile/balance and the byok.list trpc query for Kilo were found.
- Single-user Mac: reading local secrets is fine; mask credentials for anything headed to a shared remote.
- Abacus.AI reference: base https://api.abacus.ai/api/v1/ with apiKey header; 404-HTML indicates wrong path, 403-JSON with "Invalid API Key" indicates a bad key.
- Kilo AI Gateway is OpenAI-compatible at https://api.kilo.ai/api/gateway/v1 (legacy ai-gateway.kilo.ai/api/v1), uses account JWT, anonymous access only reaches :free models, and has no FIM /completions endpoint.
- Client key wiring (Zed, editors, GUIs): clients read keys from keychain/env as <PROVIDER_ID>_API_KEY, never from settings.json, and append the path suffix themselves.
- Pitfall: do not conclude an API is down from an HTML 404, since many provider hosts serve marketing pages for bad paths.

## Concepts
- API key testing
- auth header styles (Bearer, query param)
- dotenv parsing without sourcing
- provider SDK source inspection for endpoints
- HTML 404 vs JSON 403 diagnosis
- Kilo AI Gateway
- Abacus.AI API
- credential storage and masking

## Files
- `~/.hermes/.env`
- `references/abacus-ai.md`
- `references/kilo-gateway.md`
- `references/client-key-wiring.md`

_Importance: 5 · Confidence: 1_
