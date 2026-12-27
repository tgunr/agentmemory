---
type: Search
title: Searched local Hermes code/docs for secrets and YouTube references
description: Exploratory grep across skills, website docs, CLI/agent Python, and kanban
resource: agentmemory://observation/obs_mxym4yq0_5f49dd3b3e53
tags: ["credential lookup", "grep search", "Hermes skills", "search"]
timestamp: 2026-12-22T11:21:00.360972+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 2
confidence: 1
---
# Summary

Ran several grep commands to locate credential and YouTube references across local Hermes paths. The only relevant result was the api-access skill documentation; the website docs, CLI/agent Python files, and kanban yielded no matches.

## Facts
- ~/.hermes/skills/integrations/api-access/SKILL.md exists and references credentials, providers, auth, and testing.
- The api-access skill has a references/ directory.
- No output was returned for ~/.hermes/hermes-agent/website/docs credential search.
- No matches for "secrets/" were found in ~/.hermes/hermes-agent/hermes_cli/*.py or ~/.hermes/hermes-agent/agent/*.py excluding tests.
- No "youtube" matches were found under ~/.hermes/kanban.
- ~/.hermes/kanban contains attachments, boards, logs, scratch-am-migrate-20261219, and workspaces.

## Concepts
- credential lookup
- grep search
- Hermes skills

## Files
- `~/.hermes/skills/integrations/api-access/SKILL.md`
- `~/.hermes/hermes-agent/website/docs`
- `~/.hermes/hermes-agent/hermes_cli/*.py`
- `~/.hermes/hermes-agent/agent/*.py`
- `~/.hermes/kanban`

_Importance: 2 · Confidence: 1_
