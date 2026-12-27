---
type: CommandRun
title: Local LLM API health check fails with connection error
description: SSH to pve.local to test local inference server on port 8080
resource: agentmemory://observation/obs_mtg6lziz_bda1502b4352
tags: ["local LLM inference", "API health check", "GGUF model", "OpenAI-compatible chat API", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:07:40.183984+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A command was run via SSH to pve.local to test whether a local LLM inference server is reachable on port 8080. The request targeted a Qwen2.5-14B GGUF model and expected the response "LOCAL_LLM_ACTIVE", but the API returned HTTP 000 (connection failed) and no reply file was generated, indicating the server is not running or not accessible.

## Facts
- SSH target: pve.local
- Model path: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- API endpoint: http://127.0.0.1:8080/v1/chat/completions
- Request asked model to reply with exactly: LOCAL_LLM_ACTIVE
- HTTP response code was 000, indicating connection failure
- /tmp/reply.json was not created
- Exit code was 0 despite the API failure

## Concepts
- local LLM inference
- API health check
- GGUF model
- OpenAI-compatible chat API
- SSH remote execution

## Files
- `/tmp/req.json`
- `/tmp/reply.json`

_Importance: 5 · Confidence: 1_
