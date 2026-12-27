---
type: CommandRun
title: Updated kilo-auto model context lengths in Hermes config
description: Set context_length for efficient, balanced, and free model variants
resource: agentmemory://observation/obs_muny5kyd_1b0a4f9ab752
tags: ["hermes config", "context_length", "LLM provider configuration", "commandrun"]
timestamp: 2026-09-30T10:12:49.618675+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

The user ran three hermes config set commands to increase context length limits for the kilo-auto provider models. Efficient and balanced variants were set to 1,000,000 tokens, while the free variant was set to 256,000 tokens. All changes were successfully persisted to the Hermes configuration file.

## Facts
- Set providers.kilocode.models.kilo-auto/efficient.context_length = 1000000
- Set providers.kilocode.models.kilo-auto/balanced.context_length = 1000000
- Set providers.kilocode.models.kilo-auto/free.context_length = 256000
- Changes written to /Users/davec/.hermes/config.yaml
- All three hermes config set commands exited with code 0 and no errors

## Concepts
- hermes config
- context_length
- LLM provider configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
