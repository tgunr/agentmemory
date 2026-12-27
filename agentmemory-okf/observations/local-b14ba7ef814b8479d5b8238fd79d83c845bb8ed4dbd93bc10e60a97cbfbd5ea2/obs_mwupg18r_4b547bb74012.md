---
type: Search
title: Search for AGENTMEMORY_AUTO_COMPRESS across ~/.hermes
description: 18 matches found in SKILL.md, scripts, and references
resource: agentmemory://observation/obs_mwupg18r_4b547bb74012
tags: ["agentmemory compression tuning", "LLM feature flags", "mem::compress latency", "search"]
timestamp: 2026-11-24T13:02:48.651138+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Searched ~/.hermes for AGENTMEMORY_AUTO_COMPRESS to understand configuration and tuning guidance. Found documentation linking the flag to ~19s compression latency and ~6% failures against a remote LLM endpoint, with recommended workaround of disabling auto-compress while keeping synthetic compression. Also found audit script and reporting script that reference the flag.

## Facts
- 18 total matches across /Users/davec/.hermes
- Files containing matches: skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md, scripts/observation-count-report.py, skills/.../scripts/audit_profile_configuration.py, skills/.../references/compression-tuning.md
- SKILL.md documents latency issue: mem::compress ~19s + ~6% failures when all four LLM feature flags enabled against remote LLM
- Recommended fix: flip AGENTMEMORY_AUTO_COMPRESS=true to false (synthetic compression still indexes observations)
- UI banner "Set AGENTMEMORY_AUTO_COMPRESS=true" is a nag, not an error; warns against re-enabling against slow OPENAI_BASE_URL
- audit_profile_configuration.py flags AUTO_COMPRESS=true with remote LLM as warning with ~19s mem::compress latency
- observation-count-report.py notes each observation triggers one LLM call when AUTO_COMPRESS=true

## Concepts
- agentmemory compression tuning
- LLM feature flags
- mem::compress latency

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/scripts/observation-count-report.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/scripts/audit_profile_configuration.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/compression-tuning.md`

_Importance: 5 · Confidence: 1_
