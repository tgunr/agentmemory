---
type: CommandRun
title: Probed Apple FM provider endpoint and config
description: Verified localhost:8001 serves the configured system model
resource: agentmemory://observation/obs_mujtcsv6_12b4790f791d
tags: ["Apple FM", "OpenAI-compatible API", "provider configuration", "localhost service probe", "commandrun"]
timestamp: 2026-09-27T12:47:23.671954+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The terminal probe confirmed the Apple FM provider configured in Hermes is reachable on localhost:8001 and responds through an OpenAI-compatible chat completions endpoint. The endpoint exposes one model, "system", and successfully generated the requested OK response.

## Facts
- ~/.hermes/config.yaml defines apple-fm with api http://localhost:8001/v1, api_key not-needed, default_model system, and discover_models true.
- The config also references apple-fm as provider at lines 305 and 330, including model system and base_url http://localhost:8001/v1 at the latter.
- No aux_models block was found in ~/.hermes/config.yaml.
- GET http://localhost:8001/v1/models returned model id "system" owned by Apple.
- POST http://localhost:8001/v1/chat/completions with model "system" streamed an assistant response containing "OK".

## Concepts
- Apple FM
- OpenAI-compatible API
- provider configuration
- localhost service probe

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
