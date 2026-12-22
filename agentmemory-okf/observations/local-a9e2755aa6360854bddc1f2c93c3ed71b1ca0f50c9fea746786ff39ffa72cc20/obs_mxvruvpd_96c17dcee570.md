---
type: conversation
title: Hermes WebUI listens on all interfaces
description: Owner preference recorded via profile tool
resource: agentmemory://observation/obs_mxvruvpd_96c17dcee570
tags: ["Hermes WebUI network binding", "0.0.0.0 vs 127.0.0.1 interface listening", "profile preference storage", "conversation"]
timestamp: 2026-12-20T11:37:49.056300+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 5
confidence: 1
---
# Summary

The profile tool remembered an owner preference that the Hermes WebUI on the mini (10.1.2.7) binds to 0.0.0.0:9120 (all interfaces) rather than only 127.0.0.1:9120. The preference was recorded with slug pref-webui-listen-interface and is now active in the profile store.

## Facts
- Hermes WebUI on mini (10.1.2.7) listens on 0.0.0.0:9120 all interfaces
- Preference slug: pref-webui-listen-interface, source: said, category: general
- Stored as preference action_id pref:pref-webui-listen-interface, status active

## Concepts
- Hermes WebUI network binding
- 0.0.0.0 vs 127.0.0.1 interface listening
- profile preference storage

_Importance: 5 · Confidence: 1_
