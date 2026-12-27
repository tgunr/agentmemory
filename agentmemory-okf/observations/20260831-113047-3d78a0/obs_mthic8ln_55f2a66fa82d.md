---
type: FileRead
title: Viewed api-key-testing skill documentation
description: skill_view(name="api-key-testing") returned SKILL.md content
resource: agentmemory://observation/obs_mthic8ln_55f2a66fa82d
tags: ["API key testing", "endpoint probing", "auth-style sweep", "HTTP error shape diagnosis", "credential management", "fileread"]
timestamp: 2026-08-31T17:23:46.952605+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The agent viewed the api-key-testing skill (SKILL.md) which documents a standard flow for verifying vendor API keys and probing unknown endpoints when documentation is thin. The skill covers key discovery order, endpoint discovery via SDK docs grepping, auth-style sweeps, and a diagnostic table for interpreting HTTP error shapes (404 vs 403 vs MethodNotAllowed) to distinguish wrong paths, bad keys, scoped keys, and wrong verbs. It also lists pitfalls including Electron Safe Storage entries being cookie-encryption keys rather than API credentials.

## Facts
- Skill: api-key-testing, version 1.0.0, author Hermes Agent, license MIT
- Path: api-key-testing/SKILL.md; skill_dir: /Users/davec/.hermes/skills/api-key-testing
- Tags: API, credentials, curl, probing, diagnosis
- Linked vendor reference: references/abacus-ai.md (Abacus.ai endpoint, auth header, action names, s2_ key scope limits)
- Standard flow: locate key, sanity-check shell var persistence, endpoint discovery via SDK docs grep, auth-style sweep (header/query/body variants), read error shapes, scope diagnosis
- Error shapes: 404 HTML marketing page = wrong base path; 404 JSON action not found = base right, action wrong; 403 on some actions = scoped/restricted key; 403 on every action = revoked/mistyped key; MethodNotAllowed names the required verb
- Pitfalls: never write keys to shared remotes; Electron <App> Safe Storage entries are cookie-encryption keys, not API keys; persist working key per user preference in ~/.hermes/.env and Notes AI/API Keys note

## Concepts
- API key testing
- endpoint probing
- auth-style sweep
- HTTP error shape diagnosis
- credential management

## Files
- `api-key-testing/SKILL.md`
- `/Users/davec/.hermes/skills/api-key-testing/SKILL.md`

_Importance: 4 · Confidence: 1_
