---
type: CommandRun
title: Checked Hugging Face auth and Qwen3-8B model accessibility
description: Probed netrc credentials and two Qwen model endpoints
resource: agentmemory://observation/obs_mt93uas8_53d1c7b43a32
tags: ["Hugging Face", "model gating", "netrc authentication", "Qwen3-8B", "commandrun"]
timestamp: 2026-08-25T20:15:45.939595+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

The command checked whether local Hugging Face credentials exist and whether the instruct and base Qwen3-8B models are accessible. No netrc entry was found, the instruct model API call failed authentication, while the base model config request redirected successfully.

## Facts
- No Hugging Face entry was found in ~/.startup/.netrc
- The Hugging Face API request for Qwen/Qwen3-8B-Instruct returned {"error":"Invalid username or password."}
- The direct resolve request for Qwen/Qwen3-8B config.json returned HTTP 307

## Concepts
- Hugging Face
- model gating
- netrc authentication
- Qwen3-8B

_Importance: 4 · Confidence: 1_
