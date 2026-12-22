---
type: CommandRun
title: Verify Hermes gateway restart, model/provider and local model list
description: Post-restart diagnostic on launchd-managed ai.hermes.gateway
resource: agentmemory://observation/obs_mta7bxkd_44360d93dd92
tags: ["Hermes gateway", "launchd / launchctl list service management", "model routing and provider configuration", "MLX quantized model listing (/v1/models)", "HTTP 504 Gateway Time-out", "commandrun"]
timestamp: 2026-08-26T14:41:13.642720+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

After relaunching the Hermes gateway, diagnostics confirmed the new PID and the configured model/provider pair, but the status endpoint exposed a 504 Gateway Time-out while the local model server on port 8000 answered with MLX-quantized Qwen3.5 models. This matters because the configured model (nous/hy3-free) may not match the models actually served by the local provider, so routing needs verification before relying on the gateway.

## Facts
- launchctl list shows ai.hermes.gateway running with PID 3695, indicating the gateway was relaunched.
- hermes status reports Model: nous/hy3-free and Provider: turboquant.
- The hermes status output also contained a 504 Gateway Time-out HTML page alongside the Nous Tool Gateway / Gateway Service banners, suggesting the status/proxy endpoint was not responding properly.
- Probe of http://127.0.0.1:8000/v1/models succeeded and returned a model list including mlx-community/Qwen3.5-4B-MLX-4bit and mlx-community/Qwen3.5-9B-4bit.
- Command exit code was 0, so the shell itself completed even though the status endpoint returned 504.

## Concepts
- Hermes gateway
- launchd / launchctl list service management
- model routing and provider configuration
- MLX quantized model listing (/v1/models)
- HTTP 504 Gateway Time-out

_Importance: 5 · Confidence: 1_
