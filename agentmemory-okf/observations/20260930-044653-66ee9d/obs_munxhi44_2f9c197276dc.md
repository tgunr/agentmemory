---
type: Search
title: Located compress dispatch points in hermes-agent codebase
description: grep for "compress" across agent/*.py excluding noise terms
resource: agentmemory://observation/obs_munxhi44_2f9c197276dc
tags: ["conversation compression", "compress dispatch", "context engine", "search"]
timestamp: 2026-09-30T09:54:06.193689+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Ran a grep across the hermes-agent agent package to find where compress is dispatched. Two relevant matches surfaced: context_engine.py documents "compress" as a host call site phase alongside "preflight", and conversation_compression.py contains a detection heuristic flagging inputs with "compact", "compress", or "context reduced to". This narrows where compress handling lives for further investigation.

## Facts
- context_engine.py:170 docstring: ``phase`` is the host call site (``"preflight"`` / ``"compress"``)
- conversation_compression.py:156 returns True when lowered text contains "compact", "compress", or "context reduced to"
- Search excluded auto, token, should, streak, fail, cooldown, telemetry, metadata, fallback, ineffective terms

## Concepts
- conversation compression
- compress dispatch
- context engine

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_engine.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`

_Importance: 5 · Confidence: 1_
