---
type: Observation
title: Created api-key-testing Hermes skill
description: skill_manage action=create for API key verification and endpoint probing
resource: agentmemory://observation/obs_mthibn7l_0ebee76f5040
tags: ["API key validation", "endpoint discovery", "auth-style sweep", "Hermes skill management", "observation"]
timestamp: 2026-08-31T17:23:19.230940+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A new Hermes skill named api-key-testing was created documenting how to verify vendor API keys, discover endpoints when docs are thin, sweep authentication styles, and interpret error responses to distinguish bad keys from scoped/revoked keys. The skill file was written to /Users/davec/.hermes/skills/api-key-testing/SKILL.md. Two advisory lint warnings were returned: a missing '## When to Use' trigger section and a dangling reference to references/abacus-ai.md that has not yet been created.

## Facts
- Skill name: api-key-testing, version 1.0.0, author Hermes Agent, license MIT
- Description: Verify vendor API keys; probe unknown API endpoints
- Written to /Users/davec/.hermes/skills/api-key-testing/SKILL.md
- Skill documents key discovery order, endpoint discovery via SDK docs grep, auth-style header sweep, and error-shape diagnosis table
- Lint warning: missing '## When to Use' section near the top
- Lint warning: body references references/abacus-ai.md which does not exist in the skill directory

## Concepts
- API key validation
- endpoint discovery
- auth-style sweep
- Hermes skill management

## Files
- `/Users/davec/.hermes/skills/api-key-testing/SKILL.md`

_Importance: 5 · Confidence: 1_
