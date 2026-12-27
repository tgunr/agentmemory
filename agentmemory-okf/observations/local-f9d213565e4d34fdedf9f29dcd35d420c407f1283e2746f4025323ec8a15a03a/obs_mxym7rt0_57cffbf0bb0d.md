---
type: CommandRun
title: Diagnostic check of Hermes auth state and skills
description: execute_code probed OAuth tokens, setup status, references, and skill directory
resource: agentmemory://observation/obs_mxym7rt0_57cffbf0bb0d
tags: ["OAuth authentication", "Hermes skills directory", "YouTube integration", "API credential validation", "commandrun"]
timestamp: 2026-12-22T11:23:11.364110+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent executed a batch of terminal commands via execute_code to inspect the Hermes environment. It confirmed Google OAuth credentials are absent (NOT_AUTHENTICATED), located an Abacus AI reference document discussing API key permission errors, enumerated shared-skill categories, and discovered YouTube skill files including a transcript fetcher. This establishes the current authentication gap and available skill surface before any integration work.

## Facts
- ~/.hermes/google_token.json, google_client_secret.json, and google_oauth_pending.json do not exist
- Google workspace setup.py --check reports NOT_AUTHENTICATED due to missing token
- abacus-ai.md contains credential/secret references including a 403 Invalid API Key error entry
- ~/.hermes/shared-skills contains autonomous-ai-agents, cnc-cam, creative, productivity, rare, research
- YouTube-related files exist under ~/.hermes/hermes-agent/skills/media/youtube-content/ including fetch_transcript.py and SKILL.md

## Concepts
- OAuth authentication
- Hermes skills directory
- YouTube integration
- API credential validation

## Files
- `~/.hermes/google_token.json`
- `~/.hermes/google_client_secret.json`
- `~/.hermes/google_oauth_pending.json`
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- `~/.hermes/skills/integrations/api-access/references/abacus-ai.md`
- `~/.hermes/shared-skills`
- `~/.hermes/hermes-agent/skills/media/youtube-content/scripts/fetch_transcript.py`
- `~/.hermes/hermes-agent/skills/media/youtube-content/SKILL.md`

_Importance: 4 · Confidence: 1_
