---
type: Observation
title: Skill create failed: missing description frontmatter
description: Attempt to create skill openwarp-providers was rolled back in a batch.
resource: agentmemory://observation/obs_mucv0uxt_4b8daf8cf4f8
tags: ["skill frontmatter", "description field requirement", "OpenWarp BYOP providers", "macOS keychain secrets", "401 error classification", "skill batch rollback", "observation"]
timestamp: 2026-09-22T15:59:42.496203+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A skill creation for openwarp-providers failed because its YAML frontmatter lacked the required description field. The entire batch was aborted and rolled back with no operations completed. The failed draft contains useful OpenWarp provider auth debugging details, but it must be re-created with a description frontmatter field.

## Facts
- skill_manage operation create for skill named openwarp-providers failed validation because the frontmatter included only name and omitted the required description field.
- The batch was aborted with failed_index 0 and completed_before_failure 0; all touched skills were rolled back.
- The skill content documents OpenWarp BYOP provider configuration in ~/.openwarp/settings.toml, including providers entries with id, name, api_type, base_url, kind open_ai_compatible, and models.
- It states API keys are stored in the macOS keychain under service dev.openwarp.OpenWarp, including AgentProviderSecrets JSON map and per-provider generic-password accounts keyed by provider uuid.
- It distinguishes 401 PAID_MODEL_AUTH_REQUIRED from 401 INVALID_TOKEN and warns that a missing Authorization header can look like a paid-model issue.
- It recommends verifying with GET base/models and POST base/responses using no header, garbage key, and real key, and quitting the app before editing settings or keychain.

## Concepts
- skill frontmatter
- description field requirement
- OpenWarp BYOP providers
- macOS keychain secrets
- 401 error classification
- skill batch rollback

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Logs/openwarp.log`

_Importance: 5 · Confidence: 1_
