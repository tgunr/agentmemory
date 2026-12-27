---
type: Error
title: Memory replace failed: no entry matched old_text
description: Hermes memory store, action: replace
resource: agentmemory://observation/obs_mu07vgly_a8505759c8d0
tags: ["memory replace", "Hermes memory", "Texas landlord-tenant eviction", "old_text not matched", "error"]
timestamp: 2026-09-13T19:38:25.360191+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

A memory replace operation attempted to overwrite a large Hermes system context entry with Texas landlord case information, but failed because no entry matched the provided old_text. The old_text contained extensive technical configuration including Ollama launchd, secrets handling, BlueBubbles removal, himalaya email, pve.local LLM, and Abacus.ai API details. The new_text described landlord davec's eviction case against tenant James West involving a trailer, verbal $150/week cash rent, and barn storage.

## Facts
- Tool: memory, action: replace
- Result: success: false, error "No entry matched ..."
- old_text contained Hermes system context: Ollama launchd agent, secrets handling, BlueBubbles removal, himalaya email, pve.local LLM, Abacus.ai API, dispatcher commands
- new_text: Texas landlord davec, tenant James West, trailer eviction, $150/week cash verbal rent, barn storage, prefers ~/Downloads markdown
- davec is in sudoers, no password needed for sudo

## Concepts
- memory replace
- Hermes memory
- Texas landlord-tenant eviction
- old_text not matched

## Files
- `~/Downloads`

_Importance: 4 · Confidence: 1_
