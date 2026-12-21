---
type: decision
title: User drops roleplay factor, asks which single local provider to keep
description: Confirmation on retiring TurboQuant vs Ollama remains open; recommendation requested
resource: agentmemory://observation/obs_mtbmjrw6_cc6994f99c36
tags: ["local model server consolidation", "Ollama", "TurboQuant (TQ)", "local LLM inference provider", "Hermes client configuration", "qwen3:14b", "pending decision", "decision"]
timestamp: 2026-08-27T14:34:59.955023+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 6
confidence: 1
---
# Summary

The agent asked the user to confirm consolidating to a single local model server by retiring TurboQuant in favor of Ollama. The user ruled out the SillyTavern roleplay workload as a consideration and instead asked the agent to recommend which single local provider should be kept. The decision is still pending and now requires a technical recommendation before any teardown (stopping :8000, redirecting /tq switches, repointing Hermes at qwen3:14b) is performed.

## Facts
- Clarify question asked: confirm retiring TurboQuant and keeping Ollama as the single local model server
- Choice A: keep Ollama, retire TQ — stop port :8000, redirect /tq switches to Ollama, point Hermes at qwen3:14b
- Choice B: keep TurboQuant, retire Ollama (would require moving SillyTavern roleplay to TQ)
- Choice C: defer, leave both running for now
- User response: "Forget roleplay, not needed, only one local provider, which should it be?"
- SillyTavern roleplay is no longer a relevant constraint for the decision
- User has not selected a choice; they want the agent's recommendation on the single local provider

## Concepts
- local model server consolidation
- Ollama
- TurboQuant (TQ)
- local LLM inference provider
- Hermes client configuration
- qwen3:14b
- pending decision

_Importance: 6 · Confidence: 1_
