---
type: file_edit
title: Patched agentmemory-hermes-integration skill with Ollama HTTP frontend blocking note
description: Added troubleshooting item #5 and renumbered REST worker item to #6
resource: agentmemory://observation/obs_mwurhb4f_62c8717a1dba
tags: ["Ollama HTTP frontend blocking", "single-threaded inference", "model loading from network volume", "troubleshooting", "file_edit"]
timestamp: 2026-11-24T13:59:47.343597+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Patched the agentmemory-hermes-integration skill documentation to add a new troubleshooting entry about Ollama's single-threaded HTTP frontend blocking during inference, including diagnosis and recommended mitigation. The prior REST worker entry was renumbered to item 6.

## Facts
- skill_manage patch on skill "agentmemory-hermes-integration" succeeded (1 operation applied)
- New item #5 documents Ollama HTTP frontend (port 11434) blocking during inference because it is single-threaded
- While a model runs inference, /api/tags, /v1/models, and health checks queue and time out; port 11434 still accepts TCP (nc -z succeeds)
- Large models (qwen3:14b) take 60-120s per token batch; loading from SAMBA/NFS mount /Volumes/AI adds load time
- Fix: wait for inference to complete; use smaller model qwen3:1.7b (under 30s) for sustained recovery workloads
- Existing item 5 (REST worker dead after brew upgrade) renumbered to item 6

## Concepts
- Ollama HTTP frontend blocking
- single-threaded inference
- model loading from network volume
- troubleshooting

_Importance: 4 · Confidence: 1_
