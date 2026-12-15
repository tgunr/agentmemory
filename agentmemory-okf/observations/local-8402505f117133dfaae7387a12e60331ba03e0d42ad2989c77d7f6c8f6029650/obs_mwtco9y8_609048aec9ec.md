---
type: Error
title: Agent Memory Compression Failures
description: Inspection of stderr.log reveals recurring XML parsing errors
resource: agentmemory://observation/obs_mwtco9y8_609048aec9ec
tags: ["XML parsing error", "LLM output validation", "WebSocket error", "OpenTelemetry (OTel)", "error"]
timestamp: 2026-11-23T14:17:31.990990+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

Examination of the agent's error log shows a systemic issue where the memory compression engine fails to produce valid XML from LLM outputs. Additionally, WebSocket connectivity issues are appearing in the OpenTelemetry (OTel) traces.

## Facts
- The agentmemory service is repeatedly failing to parse compression XML
- Multiple observation IDs (e.g., obs_mwtcfwsm_f124cb855e34) show "Failed to parse compression XML" warnings
- There are multiple [OTel] WebSocket errors present in the logs
- The failures occur during the post_tool_call hook with compression set to "llm"

## Concepts
- XML parsing error
- LLM output validation
- WebSocket error
- OpenTelemetry (OTel)

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 6 · Confidence: 1_
