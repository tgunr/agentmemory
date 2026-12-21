---
type: Search
title: Listed 7 configuration skills in Hermes skill registry
description: skills_list(category="configuration") returned success with 7 skills
resource: agentmemory://observation/obs_mt9zdxju_e380850ea5bf
tags: ["Hermes skills registry", "skills_list", "skill_view", "configuration skills", "config layering", "secrets externalization", "gateway lifecycle", "fallback providers", "search"]
timestamp: 2026-08-26T10:58:50.006232+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 3
confidence: 1
---
# Summary

The agent queried the skills registry for configuration-related skills and discovered seven available Hermes configuration skills covering browser-use keys, config layering, fallback providers, gateway control, secrets externalization, SSH terminal fixes, and a post-reboot checklist. This establishes the catalog of configuration guidance available for subsequent skill_view calls.

## Facts
- skills_list with category "configuration" succeeded; categories array contains only "configuration"
- count: 7 skills total
- hermes-browser-use-key — Wire Browser Use cloud browser in Hermes from Notes.
- hermes-config-layering — Profile configs should overlay a global base, not fork it.
- hermes-fallback-providers — Configure a Hermes backup/failover provider.
- hermes-gateway-control — Restart Hermes gateway when blocked by the lifecycle guard.
- hermes-secrets — Externalize Hermes secrets to .env; purge leaked tokens.
- hermes-ssh-terminal — SSH terminal errors: fix TERMINAL_SSH_* env vars and bashrc
- post-reboot-checklist — Run after a Hermes desktop/cli restart to verify TERMINAL_CWD leak and gateway cwd.
- Hint returned: use skill_view(name) to see full content, tags, and linked files

## Concepts
- Hermes skills registry
- skills_list
- skill_view
- configuration skills
- config layering
- secrets externalization
- gateway lifecycle
- fallback providers

## Files
- `.env`
- `bashrc`

_Importance: 3 · Confidence: 1_
