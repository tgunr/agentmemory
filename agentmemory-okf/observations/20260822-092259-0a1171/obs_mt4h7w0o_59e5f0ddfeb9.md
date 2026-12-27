---
type: Search
title: Nous provider configuration matches in Hermes config
description: Searched /Users/davec/.hermes/config.yaml for nous|inference-api.nousresearch
resource: agentmemory://observation/obs_mt4h7w0o_59e5f0ddfeb9
tags: ["configuration search", "Nous provider", "Hermes config", "YAML configuration", "search"]
timestamp: 2026-08-22T14:31:24.117488+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

A search_files operation found 7 occurrences of the patterns "nous" or "inference-api.nousresearch" in the Hermes configuration YAML. The matches reveal the Nous AI provider is configured with its inference API base URL, portal URL, model catalog URL, and appears in provider lists and an OAuth-related comment. This matters because it documents the integration endpoints for the Nous provider within the agent's configuration.

## Facts
- 7 total matches found in /Users/davec/.hermes/config.yaml
- Line 4: provider: nous
- Line 5: base_url: https://inference-api.nousresearch.com/v1
- Line 697: portal_url: https://portal.nousresearch.com
- Line 729: url: https://hermes-agent.nousresearch.com/docs/api/model-catalog.json
- Line 1037: - nous-provider
- Line 1063: - dashboard_auth/nous
- Line 1117: #   nous         (OAuth — hermes auth) — Nous Portal

## Concepts
- configuration search
- Nous provider
- Hermes config
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
