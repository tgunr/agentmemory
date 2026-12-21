---
type: Error
title: Skill patch blocked: SKILL.md not loaded before write
description: Attempted to patch skill 'nous-inference-api' via skill_manage, rejected by guard
resource: agentmemory://observation/obs_mt4ho5mp_e15653a5ebf1
tags: ["skill management (skill_manage / skill_view)", "SKILL.md front matter metadata", "read-before-write guardrail", "Nous Research Inference API", "HTTP 403 WAF user-agent fix", "LLM content: null response trap", "error"]
timestamp: 2026-08-22T14:44:03.070178+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

An attempt was made to patch the 'nous-inference-api' skill's front matter and usage section, but the write was blocked because the SKILL.md content had not been loaded in the current turn. This is a guardrail against blind edits; the operation must be retried after reading the skill.

## Facts
- skill_manage action=patch on skill 'nous-inference-api' was refused with error: "Refusing background curator patch for skill 'nous-inference-api': the current SKILL.md content has not been loaded in this review turn."
- The error includes _read_before_write_required: true, meaning the skill content must be read first.
- Required remediation: call skill_view(name) for SKILL.md (or skill_view(name, file_path=...) for a supporting file), then retry the write using the just-returned content.
- The intended patch targets the YAML front matter header plus the "When to Use" section, adding related_skills: [model-selection-routing, ollama-management, mlops-tools] and tags [nous, inference-api, benchmarking, llm, model-comparison]; the skill version is 1.0.0, author Hermes Agent, license MIT.
- Patch also adds explicit triggers: HTTP 403 code 1010 from inference-api.nousresearch.com/v1/chat/completions and content: null from tencent/hy3; notes not to use for interactive chat (Hermes gateway) but for scripted/backend measurement.

## Concepts
- skill management (skill_manage / skill_view)
- SKILL.md front matter metadata
- read-before-write guardrail
- Nous Research Inference API
- HTTP 403 WAF user-agent fix
- LLM content: null response trap

## Files
- `skills/nous-inference-api/SKILL.md`

_Importance: 4 · Confidence: 1_
