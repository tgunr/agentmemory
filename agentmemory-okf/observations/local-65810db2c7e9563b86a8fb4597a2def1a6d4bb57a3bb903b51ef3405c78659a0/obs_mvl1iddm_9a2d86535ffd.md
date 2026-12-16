---
type: Search
title: Technical limitations of TypeSafe AI's Jev model
description: Analysis of context window, calibration, and verification failures
resource: agentmemory://observation/obs_mvl1iddm_9a2d86535ffd
tags: ["context window limits", "out-of-distribution calibration", "Expected Calibration Error (ECE)", "probability distribution sparsity", "agentic verification failure", "jev-ood-calibration", "search"]
timestamp: 2026-10-23T14:03:08.981128+00:00
source: agentmemory
session_id: local-65810db2c7e9563b86a8fb4597a2def1a6d4bb57a3bb903b51ef3405c78659a0
importance: 8
confidence: 1
---
# Summary

The search results reveal critical production risks for the Jev model, specifically regarding context window limits, unreliable confidence/calibration metrics, and the inability to verify if proposed actions actually succeeded in the target environment.

## Facts
- Jev has a 32K context window which acts as a hard failure boundary; exceeding it causes call failures rather than degradation.
- Confidence scores in Jev are poorly calibrated for out-of-distribution (OOD) tasks (ECE 0.107 vs 0.024 noise floor).
- Probability distributions are sparse; 1,051 out of 2,000 option probabilities were exactly 0.00.
- A "category error" exists where high action probability (e.g., 0.95) does not correlate with successful execution in the application environment.
- Booleans tend to be underconfident at T=0.66.

## Concepts
- context window limits
- out-of-distribution calibration
- Expected Calibration Error (ECE)
- probability distribution sparsity
- agentic verification failure
- jev-ood-calibration

_Importance: 8 · Confidence: 1_
