---
type: Observation
title: Memory replace staged for legal preferences
description: User memory update pending approval via /memory pending
resource: agentmemory://observation/obs_mu5ps69h_9b8d43def5ee
tags: ["memory staging", "legal document handling", "text evidence preservation", "court filing preferences", "observation"]
timestamp: 2026-09-17T15:58:35.955513+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A memory replace was staged to expand user memory with legal/court document preferences and text evidence handling rules, pending user approval. The change supplements an existing git branch instruction with formatting requirements for court filings and evidence preservation.

## Facts
- Memory replace action staged with pending_id 10f532de, not yet applied
- Old memory content only specified git branch `local` in ~/.hermes/hermes-agent for routine commits
- New content adds legal/court preferences: markdown sources in ~/Downloads/<Case>/; print 2 copies; fill blanks before printing; attach receipts; no self-help eviction (§92.008/§92.0081)
- New content adds text evidence rules: preserve verbatim including typos; append real-time messages before end-of-transcript marker with HH:MM:SS AM/PM timestamp
- Requires approval via /memory pending (approve to apply, discard to drop)

## Concepts
- memory staging
- legal document handling
- text evidence preservation
- court filing preferences

_Importance: 5 · Confidence: 1_
