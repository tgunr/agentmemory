---
type: CommandRun
title: LLM completion probe returns 401 authentication error
description: RAM check and model probe on localhost:8000
resource: agentmemory://observation/obs_mta62s7e_26bf581b0b74
tags: ["LLM inference server", "Hugging Face Hub authentication", "model repository access", "vLLM", "commandrun"]
timestamp: 2026-08-26T14:06:07.176045+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

After confirming 9.4 GiB of free RAM, a quick completion probe was sent to a local inference server at port 8000 using model qwen3-14b-tq4. The request failed with a 401 Client Error originating from Hugging Face Hub, indicating the model repository was not found and authentication credentials were missing or invalid. This suggests the model may not be accessible or the server is attempting to fetch it from Hugging Face without proper auth.

## Facts
- 9.4 GiB RAM free after model load
- POST to http://127.0.0.1:8000/v1/chat/completions with model qwen3-14b-tq4 returned 401 Client Error
- Error source: huggingface.co API - Repository Not Found for https://huggingface.co/api/models/qwen3-14b-tq4/revision/main
- Authentication failure: invalid username or password for gated/private repo access
- Probe used max_tokens=1, temperature=0, message "ping"

## Concepts
- LLM inference server
- Hugging Face Hub authentication
- model repository access
- vLLM

_Importance: 5 · Confidence: 1_
