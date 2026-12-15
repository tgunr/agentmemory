---
type: WebFetch
title: Scrape SubQ Snap Decision API Documentation
description: Extracting API usage and response structure for Snap decisions
resource: agentmemory://observation/obs_mx7939ip_06c6bf70dab4
tags: ["SubQ Snap", "noul question type", "choice question type", "score question type", "decision workflow", "API integration", "webfetch"]
timestamp: 2026-12-03T07:45:59.281802+00:00
source: agentmemory
session_id: local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c
importance: 5
confidence: 1
---
# Summary

The agent executed a browser script to scrape the SubQ documentation regarding the "Make a decision" and "Decisions API" pages. This provides the necessary technical specification for integrating Snap decision workflows into the application.

## Facts
- SubQ Snap supports three question types: noul (yes/no probability 0-1), choice (named options with probabilities), and score (ordered levels 2-10 with probabilities).
- API endpoint identified: https://api.subq.ai/v1/systemone
- Request payload requires model, state, and a questions object containing type, instructions, and criteria.
- Response structure provides answers mapped to question names (e.g., answers.escalate.noul).

## Concepts
- SubQ Snap
- noul question type
- choice question type
- score question type
- decision workflow
- API integration

_Importance: 5 · Confidence: 1_
