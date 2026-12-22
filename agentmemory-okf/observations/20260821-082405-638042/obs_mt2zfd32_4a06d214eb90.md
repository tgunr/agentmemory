---
type: CommandRun
title: Fetched Fireworks AI pricing page via curl
description: Terminal command scraped fireworks.ai/pricing to gather inference, fine-tuning, and GPU deployment rates
resource: agentmemory://observation/obs_mt2zfd32_4a06d214eb90
tags: ["Fireworks AI", "serverless inference", "fine-tuning pricing", "GPU on-demand pricing", "per-token pricing", "commandrun"]
timestamp: 2026-08-21T13:25:33.556320+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 2
confidence: 1
---
# Summary

The agent ran a curl command against the Fireworks AI pricing page and stripped HTML to extract text for cost estimation. The data covers serverless inference, fine-tuning, serverless training, and on-demand GPU rates, which are relevant for budgeting model deployment and training workloads.

## Facts
- Serverless inference embeddings: base model up to 150M input tokens at $0.008 per 1M tokens; 150M-350M tier at $0.016 per 1M; Qwen3 8B listed at $0.1.
- Fine-tuning prices are per 1M training tokens: LoRA SFT/DPO $0.50 for models up to 16B, $3.00 for 16.1B-80B, $6.00 for 80B-300B (e.g. Qwen3-235B, gpt-oss-120B), $10.00 for over 300B (e.g. DeepSeek V3, Kimi K2); full-parameter SFT is double ($2.00/$12.00/$24.00/$40.00).
- Serverless Training API per 1M: Qwen 3.5 9B prefill $0.66, cached prefill $0.132, sample $1.995, train $1.463; Qwen 3.6 27B $1.86/$0.372/$5.595/$4.103; Kimi K3 $10.87/$2.17/$27.11/$32.55.
- On-demand GPU hourly pricing (up to Aug 31 vs from Sep 1): H100 80GB $7.00→$8.00, H200 141GB $7.00→$8.00, B200 180GB $10.00→$13.00, B300 288GB $12.00→$15.00, GB300 288GB $18.00→$20.00.
- Region-restricted deployments carry a 1.5x premium; serverless offers $1 in free credits and postpaid billing.

## Concepts
- Fireworks AI
- serverless inference
- fine-tuning pricing
- GPU on-demand pricing
- per-token pricing

_Importance: 2 · Confidence: 1_
