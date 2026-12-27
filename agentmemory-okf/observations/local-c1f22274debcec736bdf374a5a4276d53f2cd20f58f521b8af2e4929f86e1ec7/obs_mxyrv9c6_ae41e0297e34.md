---
type: discovery
title: Viewed personal-assistant:weather-trip-briefing skill definition
description: skill_view call returned skill metadata and operational rules
resource: agentmemory://observation/obs_mxyrv9c6_ae41e0297e34
tags: ["skill_view", "weather briefing", "personal-assistant plugin", "travel skill", "discovery"]
timestamp: 2026-12-22T14:01:25.254377+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 3
confidence: 1
---
# Summary

The agent retrieved the weather-trip-briefing skill definition via skill_view. The skill checks origin and destination weather for trips and produces packing/travel advice, with explicit prohibitions against inventing forecasts or taking irreversible actions. It references weather-playbook.md and standing-orders.md for source, freshness, and pre-action rules.

## Facts
- Skill name: personal-assistant:weather-trip-briefing
- Skill directory: /home/davec/.hermes/plugins/personal-assistant/skills/weather-trip-briefing
- Readiness status: available
- Category: travel; tags: travel, weather, briefing, packing, nudge
- Linked references: references/standing-orders.md, references/weather-playbook.md
- Part of personal-assistant plugin with sibling skills such as r1-trip, travel-action-orchestrator, trip-concierge, and rideshare-booking
- Skill must not invent forecasts, claim live checks without a source, or take irreversible actions from weather alone

## Concepts
- skill_view
- weather briefing
- personal-assistant plugin
- travel skill

## Files
- `/home/davec/.hermes/plugins/personal-assistant/skills/weather-trip-briefing`
- `/home/davec/.hermes/plugins/personal-assistant/skills/weather-trip-briefing/references/weather-playbook.md`
- `/home/davec/.hermes/plugins/personal-assistant/skills/weather-trip-briefing/references/standing-orders.md`

_Importance: 3 · Confidence: 1_
