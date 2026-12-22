---
type: Error
title: Profile tool call rejected due to schema validation failure
description: Tool 'pa' operation 'profile' failed argument validation
resource: agentmemory://observation/obs_mxvrsbf5_40e97f636d25
tags: ["schema validation", "profile operation", "additionalProperties", "Hermes WebUI", "error"]
timestamp: 2026-12-20T11:35:49.450071+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation captured a failed invocation of the 'pa' tool with operation 'profile'. The call carried preference data (user identity, quiet hours, business goals, and Hermes WebUI network settings) but was rejected because the data object schema does not permit 'answers' or 'section' properties. The schema appears designed for travel logistics rather than general profile preferences, so the preference data was not stored.

## Facts
- Tool call to 'pa' with operation 'profile' was rejected; tool was NOT invoked
- Validation error: additionalProperties at arguments.data — 'answers' and 'section' were unexpected properties
- Payload contained user preferences: name "Call me TG", quiet hours 17:00-midnight, timezone CST (UTC-06:00), business goal (CNC woodworking, laser cutting/etching, 3D printing, epoxy inlays)
- Payload contained Hermes WebUI config: runs on mini at 10.1.2.7, listening on 0.0.0.0:9120 (all interfaces)
- The accepted data schema is travel/trip-oriented (segments, carriers, airport_lead_minutes, wakes, etc.) and does not include 'answers' or 'section'

## Concepts
- schema validation
- profile operation
- additionalProperties
- Hermes WebUI

_Importance: 5 · Confidence: 1_
