---
type: Error
title: OpenWarp provider skill creation blocked by 60-char description limit
description: skill_manage create for skill 'openwarp-providers' aborted and rolled back; details must move into the skill body
resource: agentmemory://observation/obs_mucv16ux_ea2ec7ae064b
tags: ["OpenWarp BYOP provider configuration", "Kilo gateway 401 diagnosis", "macOS keychain provider secrets", "settings.toml agent config", "skill description length limit", "error"]
timestamp: 2026-09-22T15:59:57.942090+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 6
confidence: 1
---
# Summary

A skill creation for OpenWarp provider debugging failed because its description exceeded the 60-character limit, aborting the whole batch and rolling back the skill. The intended skill body contains detailed config, keychain, and 401-diagnosis guidance that should be preserved and moved into the body with a short description.

## Facts
- skill_manage create for skill 'openwarp-providers' failed: description was 148 chars, over the 60-char system-prompt budget; new skills must be one sentence, trigger first, ending with a period.
- The skill index truncates longer descriptions to 57 chars plus '...', destroying the routing signal; detail belongs in the skill body.
- Batch aborted with 0 operations completed before failure and all touched skills rolled back.
- Skill content targets OpenWarp BYOP config: live config is ~/.openwarp/settings.toml; the Application Support dir holds only warp.sqlite, models-dev.json, and MCP logs.
- [agents.warp_agent] providers[] entries need non-empty uuid id, clean name, api_type open_ai_resp with POST to base_url/responses, base_url, kind open_ai_compatible, and models[]; an empty id produces 'requires a configured BYOP provider' and logs SaveAgentProviderEdits with provider_id empty.
- API keys are in macOS keychain service dev.openwarp.OpenWarp: AgentProviderSecrets JSON map keyed by provider_id plus per-provider generic-password accounts keyed by provider uuid; re-save after any id change since entries are not migrated.
- Kilo 401 signatures: PAID_MODEL_AUTH_REQUIRED means no Authorization header was sent (not a bad key or paid tier), INVALID_TOKEN means invalid or revoked key; a bare key without Bearer fails like no header; an old apiTokenPepper token is revoked.
- Verification: GET base/models then POST /responses with no header, garbage key, and real key; hash-compare keychain secret without printing it; quit the app before editing settings.toml or keychain because is_settings_sync_enabled lets a running app overwrite edits; prove success with a real completion using the key read back from keychain.
- Gotchas: Rust TOML accepts multi-line inline tables while python tomllib rejects them (parser difference, not corruption); BYOP logic ships in the binary so local greps return nothing; never echo API keys, hash-compare instead and rotate any pasted key.

## Concepts
- OpenWarp BYOP provider configuration
- Kilo gateway 401 diagnosis
- macOS keychain provider secrets
- settings.toml agent config
- skill description length limit

## Files
- `~/.openwarp/settings.toml`

_Importance: 6 · Confidence: 1_
