---
type: CommandRun
title: Tested kilo-auto/efficient model via Kilo API gateway
description: Curl request to api.kilo.ai returned a BYOK permission/tier error
resource: agentmemory://observation/obs_mwurojdy_5abb7c1cc138
tags: ["BYOK API gateway", "model subscription tier permissions", "curl chat completions testing", "commandrun"]
timestamp: 2026-11-24T14:05:24.646918+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A test was run to verify whether the kilo-auto/efficient model was usable through the Kilo API gateway with the current credentials. The request was rejected by the provider because the key lacks permission for that model on the subscribed tier, so the model cannot be used without changing credentials, plan, or model choice. This is useful when choosing a fallback model for local agent operations.

## Facts
- Command used curl with --max-time 30 against the Kilo gateway chat completions endpoint, sending model kilo-auto/efficient and a single user message that requested an XML output.
- Response was a JSON body with error_type byok_error stating the API key does not have permission to access the model and the model is not available in the subscription tier.
- Shell exit code was 0 despite the API-level error, so the failure would not be detected by exit status alone; output was truncated with head -c 1000.
- Execution duration was about 2447 ms; no error field was populated in the tool result.

## Concepts
- BYOK API gateway
- model subscription tier permissions
- curl chat completions testing

_Importance: 3 · Confidence: 1_
