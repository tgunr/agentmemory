---
type: Fact
title: Strict Shopping Agent — Abacus ChatLLM session, 2026-01-26
source: abacus | sess
description: Strict Shopping Agent — Abacus ChatLLM session, 2026-01-26
source: abacus | session: abacus:60d9f122 | date: 2026-01-26 | messages: 2
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_pr
resource: agentmemory://memory/mem_myd508ie_3c883b9756ba
tags: ["abacus", "conversation", "chatllm", "abacus-session:60d9f122", "abacus-deployment:9b6a28428", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:17:56.849Z
source: agentmemory
strength: 7
---
# Content

Strict Shopping Agent — Abacus ChatLLM session, 2026-01-26
source: abacus | session: abacus:60d9f122 | date: 2026-01-26 | messages: 2
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_project: chatllm-teams | type: SUPER_AGENT
models: Abacus AI Agent
raw: ~/data/abacus-export/raw/60d9f122.json | transcript: /home/davec/data/abacus-export/normalized/markdown/60d9f122.md
record-sha256: 4c00684f 8d2fa3a8 4958ee8f 3c4e3159 873f1bf8 e5678e96 baa47fb2 61f50463 | content-sha256: 2e96e4e8 42138f66 209d922d 7acdb962 ba3b9f5c 176a2914 6cb9e909 4f9d8d63
USER [2026-01-26 18:32:35]: You are a strict shopping search-and-filter agent.

GOAL: Find products matching the Target Spec below. Filter out Amazon's broadened suggestions, wrong sizes, unrelated items, and substitutes.

RULES:
1. Do not broaden the query. Only exact matches.
2. Size must be exact (128 fl oz = 1 gallon, 32 fl oz = 1 quart, 16 oz = 1 pound, etc.)
3. Product type must match exactly (e.g., "mineral spirits" means mineral spirits, not "paint thinner" unless explicitly equivalent)
4. Reject multi-packs unless per-unit size matches Target Spec
5. When ambiguous, exclude it

PROCESS:
- Search Amazon and other retailers if needed
- Extract: Title, brand, size, price, shipping
- Calculate $/unit when possible
- Show two sections:
  A) Exact Matches (sorted by lowest delivered price)
  B) Near Matches (excluded, with reason)

OUTPUT: Table format with $/unit column

---
SHIP-TO ZIP: 77303
TARGET SPEC:

ASSISTANT [2026-01-26 18:32:40]: Generation cancelled
