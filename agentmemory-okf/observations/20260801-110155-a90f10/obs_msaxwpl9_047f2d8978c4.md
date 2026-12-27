---
type: Error
title: skill_manage patch refused: read-before-write guard triggered
description: local-model-providers skill patch blocked because SKILL.md was not loaded in this review turn
resource: agentmemory://observation/obs_msaxwpl9_047f2d8978c4
tags: ["skill patch read-before-write guard", "Hermes profile config", "local model providers", "error"]
timestamp: 2026-08-01T22:25:30.761122+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A patch to the local-model-providers skill was rejected by a read-before-write guard because SKILL.md content had not been loaded in the current review turn. The attempted content documents critical profile-aware configuration behavior for Hermes local model providers, including that providers must be registered in the active profile's config.yaml and that hermes config set targets only the active profile. The write must be retried after calling skill_view to load the current skill content.

## Facts
- Tool skill_manage with action "patch" on skill "local-model-providers" returned success: false
- Error message: Refusing background curator patch for skill 'local-model-providers': the current SKILL.md content has not been loaded in this review turn
- Required remediation: call skill_view(name) for SKILL.md, or skill_view(name, file_path=...) for a supporting file, then retry the write using returned content
- _read_before_write_required flag is true
- Attempted new content documents that Hermes profile-active sessions read ~/.hermes/profiles/<name>/config.yaml, not ~/.hermes/config.yaml
- hermes config set has no --profile flag and HERMES_PROFILE env is ignored by hermes config path
- Provider invocation: hermes chat --provider llamacpp --model llama3.2:3b
- Referenced supporting file: references/hermes-llamacpp-provider.md

## Concepts
- skill patch read-before-write guard
- Hermes profile config
- local model providers

## Files
- `references/hermes-llamacpp-provider.md`

_Importance: 4 · Confidence: 1_
