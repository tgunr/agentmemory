---
type: discovery
title: Viewed personal-assistant core skill documentation
description: Loaded the persistent PA control plane skill overview and its sibling skill list
resource: agentmemory://observation/obs_my1ovgd7_73fec28378de
tags: ["personal assistant control plane", "durable follow-through", "replay-safe actions", "reconciliation state", "checkpoint resume", "bounded domain workflows", "discovery"]
timestamp: 2026-12-24T15:00:54.043416+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 6
confidence: 1
---
# Summary

Loaded the core personal-assistant skill, which defines the persistent PA control plane layered over Hermes. It documents ownership boundaries, opt-in operations, authorization scoping, multilingual/provider etiquette, checkpointing, and the available sibling workflows.

## Facts
- Skill invoked: personal-assistant:personal-assistant; success true; duration 145ms
- Plugin owns durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes retains provider tools, credentials, scheduling, policy, and conversation transport; PA adds bounded workflows for calendar, inbox, meetings, household admin, shopping, travel
- Installation starts no jobs; Daily Ops and conversation delivery are opt-in
- Exact-action authorization applies only when a PA workflow prepares a matching scope; capability/credential rows never grant provider-action authority
- Language rules: reply in user's language; polite local language toward providers (JP keigo, KR 존댓말); use Latin-letter passport name; international phone format; state times with timezone
- Checkpoints saved via pa(action=action_upsert, data={action_type: note, action_kind: checkpoint}) to resume later sessions
- "grill me" triggers pa-setup interview flow
- Sibling skills include agent-wallet-payments, airline-check-in, answering-calls, daily-ops, follow-through, food-delivery-to-hotel, hotel-check-in, itinerary-intake, pa-access, pa-setup, phone-calls, provider-message-refund, r1-r8 travel/shopping workflows, research, restaurant-reservations, rideshare-booking, travel-* orchestration, trip-concierge, trip-nudges, tripcom-flight-hotel-booking, weather-trip-briefing

## Concepts
- personal assistant control plane
- durable follow-through
- replay-safe actions
- reconciliation state
- checkpoint resume
- bounded domain workflows

_Importance: 6 · Confidence: 1_
