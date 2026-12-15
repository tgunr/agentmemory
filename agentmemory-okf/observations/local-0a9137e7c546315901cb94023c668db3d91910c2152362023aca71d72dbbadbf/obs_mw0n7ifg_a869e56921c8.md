---
type: CommandRun
title: Introspect fpbx GraphQL Schema
description: Querying mutation payloads and ring strategies via Python
resource: agentmemory://observation/obs_mw0n7ifg_a869e56921c8
tags: ["GraphQL introspection", "fpbx", "mutation payloads", "ring strategies", "commandrun"]
timestamp: 2026-11-03T12:07:06.496368+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 5
confidence: 1
---
# Summary

The system ran a Python script to introspect the GraphQL schema of the fpbx module. This identifies the required input fields for key mutations and the valid enum values for ring strategies.

## Facts
- updateFollowMePayload fields: status, message, clientMutationId
- addRingGroupPayload fields: status, message, response, clientMutationId
- addInboundRoutePayload fields: inboundRoute, status, message, clientMutationId
- Available ring strategies: ringallv2, ringallv2prim, ringall, ringallprim, hunt, huntprim, memoryhunt, memoryhuntprim, firstavailable, firstnotonphone

## Concepts
- GraphQL introspection
- fpbx
- mutation payloads
- ring strategies

## Files
- `/tmp/voipboot`

_Importance: 5 · Confidence: 1_
