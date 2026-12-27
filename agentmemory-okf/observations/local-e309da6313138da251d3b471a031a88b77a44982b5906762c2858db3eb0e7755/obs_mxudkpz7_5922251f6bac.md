---
type: Search
title: FailoverReason enum definition located in error_classifier.py
description: Search for FailoverReason class and is_rate_limited in agent/*.py
resource: agentmemory://observation/obs_mxudkpz7_5922251f6bac
tags: ["error classification", "failover reasons", "rate limiting", "search"]
timestamp: 2026-12-19T12:10:14.275801+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

A grep search in the hermes-agent repo found the FailoverReason enum in agent/error_classifier.py, enumerating all failure classification reasons used for recovery strategy selection. The is_rate_limited function search produced no visible output in the truncated result.

## Facts
- FailoverReason enum is defined in agent/error_classifier.py at line 38
- It contains 21+ reason values: auth, auth_permanent, billing, rate_limit, upstream_rate_limit, upstream_blocked, region_blocked, overloaded, server_error, timeout, ssl_cert_verification, context_overflow, payload_too_large, image_too_large, image_corrupt, model_not_found, provider_policy_blocked, data_policy_denied, content_policy_blocked, guardrail_blocked, model_entitlement, incomplete_response
- The grep for is_rate_limited returned no visible results in the truncated output
- Repository path: ~/.hermes/hermes-agent

## Concepts
- error classification
- failover reasons
- rate limiting

## Files
- `~/.hermes/hermes-agent/agent/error_classifier.py`

_Importance: 4 · Confidence: 1_
