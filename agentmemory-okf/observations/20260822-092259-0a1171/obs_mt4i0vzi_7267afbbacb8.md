---
type: Error
title: free-model-benchmark skill creation rejected: description too long
description: skill_manage create action failed because YAML description exceeded 60-char system-prompt budget
resource: agentmemory://observation/obs_mt4i0vzi_7267afbbacb8
tags: ["skill management", "MLOps", "LLM benchmarking", "Nous Inference API", "skill description length constraint", "error"]
timestamp: 2026-08-22T14:53:57.099635+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

The agent tried to register a new MLOps skill for empirically benchmarking free Nous-hosted models via the live API, but skill_manage rejected the create action because the YAML description field was 72 characters, exceeding the 60-character system-prompt budget. The error mandates a one-sentence description starting with the trigger word and ending with a period, with all details moved into the skill body.

## Facts
- Skill name: free-model-benchmark; category: mlops; action: create
- Error: Description is 72 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + "...", destroying the routing signal
- Fix: shorten description; move detail into the skill body
- Skill targets benchmarking free Nous Inference API models for latency and answer quality
- Referenced script path: ~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py
- Referenced auth path: ~/.hermes/shared/nous_auth.json (access_token) or NOUS_API_KEY env var

## Concepts
- skill management
- MLOps
- LLM benchmarking
- Nous Inference API
- skill description length constraint

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`
- `~/.hermes/shared/nous_auth.json`
- `references/example_prompts.txt`
- `references/rubric.md`

_Importance: 4 · Confidence: 1_
