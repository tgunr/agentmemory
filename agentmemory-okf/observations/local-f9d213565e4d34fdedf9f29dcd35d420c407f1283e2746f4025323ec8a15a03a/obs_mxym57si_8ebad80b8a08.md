---
type: FileRead
title: Read api-access skill references and SKILL.md
description: Listed provider reference files and displayed skill overview
resource: agentmemory://observation/obs_mxym57si_8ebad80b8a08
tags: ["API access skill", "provider auth styles", "key testing workflow", "credential discovery", "fileread"]
timestamp: 2026-12-22T11:21:12.114064+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to list the api-access skill's references directory and display the first 120 lines of SKILL.md. The skill is a class-level umbrella for talking to third-party provider APIs, with verified references for Abacus.AI, Kilo AI Gateway, and Apple Music. It documents a general workflow for testing API keys including credential discovery, base path confirmation, auth style variants, and SDK source inspection for undocumented endpoints.

## Facts
- References directory contains: abacus-ai.md, apple-music.md, kilo-gateway.md
- SKILL.md defines api-access skill for third-party API endpoints, auth styles, and key testing
- Verified providers: Abacus.AI (base https://api.abacus.ai/api/v1/, apiKey header), Kilo AI Gateway (OpenAI-compatible https://api.kilo.ai/api/gateway/v1, account JWT, no FIM /completions), Apple Music (https://api.music.apple.com, ES256 JWT + Music-User-Token)
- Workflow includes: find credentials in Apple Notes/~/.hermes/.env, confirm base path, try documented auth then variants, read provider SDK source for undocumented endpoints
- Keychain "Safe Storage" entries are Electron cookie-encryption keys, not API keys

## Concepts
- API access skill
- provider auth styles
- key testing workflow
- credential discovery

## Files
- `~/.hermes/skills/integrations/api-access/SKILL.md`
- `~/.hermes/skills/integrations/api-access/references/abacus-ai.md`
- `~/.hermes/skills/integrations/api-access/references/apple-music.md`
- `~/.hermes/skills/integrations/api-access/references/kilo-gateway.md`

_Importance: 3 · Confidence: 1_
