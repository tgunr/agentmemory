---
type: Error
title: Skill patch blocked: SKILL.md not loaded before write
description: Attempted background curator patch to skill 'local-model-providers' was refused
resource: agentmemory://observation/obs_msam1v38_a9a8785d59a2
tags: ["Hermes agent configuration", "profiles config.yaml", "LLM provider registration", "context window minimum 64K", "llama-server launchd plist", "skill patch read-before-write guard", "error"]
timestamp: 2026-08-01T16:53:35.775226+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 6
confidence: 1
---
# Summary

A background curator tried to patch the local-model-providers skill to replace stale Testing instructions that referenced the venv path and the outdated custom:PROVIDER_NAME form. The write was rejected because SKILL.md had not been read in the current review turn, so no skill content changed. The attempted patch documents profile-specific config locations, bare --provider invocation, the mandatory 64K context floor, and the broken Apple Llama app :8080 server.

## Facts
- The skill_manage patch for skill 'local-model-providers' failed with: "Refusing background curator patch for skill 'local-model-providers': the current SKILL.md content has not been loaded in this review turn."
- Error requires _read_before_write_required: true; the agent must call skill_view(name) or skill_view(name, file_path=...) for SKILL.md or a supporting file, then retry the write.
- The intended patch replaced outdated Testing guidance (which used venv path ~/.hermes/hermes-agent-afm/venv/bin/hermes and --provider custom:PROVIDER_NAME) with corrected guidance about Hermes profile configs, provider invocation, and the 64K context floor.
- Documented root cause: under a named profile (e.g. ai), Hermes reads ~/.hermes/profiles/<name>/config.yaml instead of ~/.hermes/config.yaml; confirm with `hermes config path`, and profile configs are write-guarded (patch/write_file refuse with "Agent cannot modify security-sensitive configuration"), so use `hermes config set providers.<name>.api 'http://127.0.0.1:PORT/v1' --force` etc.
- Current Hermes resolves a bare provider name to providers.<name> in config; `custom:<name>` is outdated, so use `hermes chat --provider llamacpp --model MODEL`.
- Hermes enforces a minimum 64,000-token context; the server's real context (`llama-server -c 65536`) and providers.<name>.context_length 65536 must match (Ollama models use ollama_num_ctx 65536), else truncation or KV-cache OOM.
- Apple's Llama app `llama serve` on port 8080 cannot serve custom models: it sets LLAMA_CACHE=/tmp/llama-empty-cache and rewrites ~/Library/Application Support/Llama/models.ini to empty on every launch, with no /models/load in that build; recommended fix is a self-run llama-server on port 8081 via a launchd plist.
- Verification steps include `hermes config get providers.<name>` and `hermes chat --provider <name> --model MODEL "Say hello"`; a 404 may relate to the /v1 trailing-slash rule (Hermes strips it), and a sub-64K error triggers the context floor fix.

## Concepts
- Hermes agent configuration
- profiles config.yaml
- LLM provider registration
- context window minimum 64K
- llama-server launchd plist
- skill patch read-before-write guard

## Files
- `references/hermes-custom-provider-recipe.md`
- `templates/llamacpp-launchd.plist`

_Importance: 6 · Confidence: 1_
