---
type: file_edit
title: Patched local-model-providers skill documentation
description: skill_manage patch action on local-model-providers SKILL.md
resource: agentmemory://observation/obs_msam2m6z_e8ad743b70e8
tags: ["Hermes custom provider", "profile config vs root config", "write-guarded configuration", "64K context window floor", "llama-server launchd", "local-model-providers", "file_edit"]
timestamp: 2026-08-01T16:54:10.878405+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the local-model-providers skill's SKILL.md, replacing the testing section. The update corrects provider invocation to use bare names instead of the outdated custom: prefix, clarifies profile-vs-root config loading and write-guard restrictions, enforces a 64K context window floor, warns that Apple's Llama app cannot serve custom models, and lists related reference and template files.

## Facts
- Tool skill_manage performed a patch on skill "local-model-providers" with 1 replacement
- Old testing section used custom:PROVIDER_NAME and a worktree venv hermes command
- New testing section instructs bare --provider <NAME>, hermes config get providers.<NAME>, and hermes chat --provider <NAME> --model MODEL
- Documented that Hermes loads profile config (~/.hermes/profiles/<name>/config.yaml), not root ~/.hermes/config.yaml, and profile config is write-guarded
- Mandated 64K context window floor: set server real context and providers.<NAME>.context_length to 65536
- Apple Llama app :8080 cannot serve custom models due to empty cache and rewritten models.ini; use own llama-server on port 8081 via launchd
- Added resource references: hermes-custom-provider-recipe.md, llamacpp-launchd.plist, apple-fm-reasoning-effort-incompatibility.md, fm-serve-api-compatibility.md, kilo-ai-gateway.md, remote-ollama-lan-bridge.md, ollama-lan.plist

## Concepts
- Hermes custom provider
- profile config vs root config
- write-guarded configuration
- 64K context window floor
- llama-server launchd
- local-model-providers

## Files
- `skills/local-model-providers/SKILL.md`

_Importance: 5 · Confidence: 1_
