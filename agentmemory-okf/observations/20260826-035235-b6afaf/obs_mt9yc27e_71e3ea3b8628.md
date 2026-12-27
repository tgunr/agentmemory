---
type: FileRead
title: Read model_switch.py: URL normalization, AWS credential signals, and curated model lists
description: Lines 2665+ of hermes_cli/model_switch.py showing provider endpoint and model catalog logic
resource: agentmemory://observation/obs_mt9yc27e_71e3ea3b8628
tags: ["URL normalization", "AWS SDK credential detection", "provider model catalog", "model-switch discovery", "fileread"]
timestamp: 2026-08-26T10:29:23.111610+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read a section of hermes_cli/model_switch.py containing helper functions for normalizing provider base URLs, recording built-in endpoints, detecting AWS SDK credentials without IMDS probing, and assembling curated per-provider model lists from static and dynamic sources.

## Facts
- _norm_url normalizes a URL by stripping whitespace, removing trailing slashes, and lowercasing.
- _record_builtin_endpoint prefers live env-override (e.g. DASHSCOPE_BASE_URL) over static inference_base_url for built-in provider dedup matching.
- _has_fast_aws_sdk_signal checks AWS_BEARER_TOKEN_BEDROCK, AWS_ACCESS_KEY_ID/SECRET, and profile/container/web-identity env vars without invoking botocore's full credential chain or IMDS.
- _has_aws_sdk_creds_for_listing returns True for any fast AWS signal, falls back to agent.bedrock_adapter.has_aws_credentials() only when slug matches current provider.
- Curated model lists combine _PROVIDER_MODELS, OPENROUTER_MODELS, nous manifest (with in-repo fallback), dynamic ollama-cloud discovery, and live LM Studio /api/v1/models probing.

## Concepts
- URL normalization
- AWS SDK credential detection
- provider model catalog
- model-switch discovery

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 5 · Confidence: 1_
