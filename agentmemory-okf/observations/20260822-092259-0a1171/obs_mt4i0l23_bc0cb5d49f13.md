---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage action=create category=mlops name=free-model-benchmark
resource: agentmemory://observation/obs_mt4i0l23_bc0cb5d49f13
tags: ["skill creation", "MLOps", "Nous Inference API", "model benchmarking", "description length constraint", "error"]
timestamp: 2026-08-22T14:53:42.936266+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The agent attempted to create an "free-model-benchmark" skill in the mlops category, but the tool rejected it because the YAML description field (92 characters) exceeded the 60-character system-prompt budget. The error instructs that descriptions must be a single sentence under 60 chars ending with a period, with all detail moved into the skill body. The skill content documents benchmarking Nous-hosted free models, including Cloudflare WAF UA requirements and model-specific reasoning quirks.

## Facts
- Skill creation failed with error: description is 92 chars, must fit 60-char system-prompt budget
- Skill name: free-model-benchmark, category: mlops, version: 1.0.0, author: Hermes Agent
- Constraint: description must be one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the YAML description field
- Skill benchmarks free Nous Inference API models for latency and answer quality
- Cloudflare WAF blocks non-browser user agents (HTTP 403, code 1010); browser UA required

## Concepts
- skill creation
- MLOps
- Nous Inference API
- model benchmarking
- description length constraint

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`
- `~/.hermes/skills/mlops/free-model-benchmark/references/example_prompts.txt`
- `~/.hermes/skills/mlops/free-model-benchmark/references/rubric.md`
- `~/.hermes/shared/nous_auth.json`

_Importance: 5 · Confidence: 1_
