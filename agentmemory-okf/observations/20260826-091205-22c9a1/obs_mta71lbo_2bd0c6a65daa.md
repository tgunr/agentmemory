---
type: FileRead
title: Read config.yaml fallback model section
description: Lines 143-162 of /Users/davec/.hermes/profiles/default/config.yaml; failover options remain commented out
resource: agentmemory://observation/obs_mta71lbo_2bd0c6a65daa
tags: ["fallback model failover", "provider configuration", "API key environment variables", "OAuth Hermes auth", "OpenAI-compatible endpoint", "fileread"]
timestamp: 2026-08-26T14:33:11.217431+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

A read of the Hermes default profile config returned the final section defining commented-out fallback model settings. This documents automatic provider failover and supported providers or environment variables, but no fallback is currently enabled. It matters for configuring resilience when the primary model is unavailable.

## Facts
- Read /Users/davec/.hermes/profiles/default/config.yaml with limit 20 and offset 143, returning lines 143-162 of 163 total lines; file size is 5800 bytes and the result is truncated with a hint to use offset 163.
- The section is labeled Fallback Model and describes automatic provider failover when the primary model is unavailable.
- Failover is documented as triggering on rate limits 429, overload 529, service errors 503, or connection failures.
- Supported providers include openrouter using OPENROUTER_API_KEY and routing to any model; openai-codex using OAuth via hermes auth for OpenAI Codex; nous using OAuth via hermes auth for Nous Portal; zai using ZAI_API_KEY for Z.AI or GLM; kimi-coding using KIMI_API_KEY for Kimi or Moonshot; kimi-coding-cn using KIMI_CN_API_KEY for Kimi or Moonshot in China; minimax using MINIMAX_API_KEY for MiniMax; minimax-cn using MINIMAX_CN_API_KEY for MiniMax in China; and bedrock using AWS IAM or boto3 for AWS Bedrock Converse API.
- Custom OpenAI-compatible endpoints can be added with base_url and key_env.
- The fallback_model block is commented out, with an example showing provider set to openrouter, so no fallback model is currently enabled.

## Concepts
- fallback model failover
- provider configuration
- API key environment variables
- OAuth Hermes auth
- OpenAI-compatible endpoint

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
