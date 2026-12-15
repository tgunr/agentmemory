---
type: Search
title: Grep for BYOK and BYOP references
description: Searching codebase for Bring Your Own Key/Provider patterns
resource: agentmemory://observation/obs_muci5yit_48f69a3b37d1
tags: ["BYOK (Bring Your Own Key)", "BYOP (Bring Your Own Provider)", "BYOE (Bring Your Own Endpoint)", "Token Usage Tracking", "GraphQL Schema Deprecation", "WASM Secret Management", "search"]
timestamp: 2026-09-22T09:59:45.409618+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The user performed a recursive grep to identify all occurrences of BYOK, BYOP, and related configuration requirements. This search mapped out how custom provider credentials and token usage metrics are handled across the WASM secrets layer, GraphQL API, and persistence models.

## Facts
- BYOK (Bring Your Own Key) and BYOP (Bring Your Own Provider) are used throughout the codebase.
- `managed_secrets_wasm` handles enterprise BYOK/BYOE credential sealing.
- `warp_graphql_schema` contains GraphQL fields like `byokTokenUsage` and deprecated `tokenUsage` fields.
- `graphql/src/api/queries/get_conversation_usage.rs` implements merging logic for warp and BYOK token usage.
- `persistence/src/model.rs` tracks `byok_tokens` and `byok_token_usage_by_category` in the persistence layer.

## Concepts
- BYOK (Bring Your Own Key)
- BYOP (Bring Your Own Provider)
- BYOE (Bring Your Own Endpoint)
- Token Usage Tracking
- GraphQL Schema Deprecation
- WASM Secret Management

## Files
- `/Users/davec/Work/openwarp/crates/managed_secrets_wasm/src/lib.rs`
- `/Users/davec/Work/openwarp/crates/warp_graphql_schema/api/schema.graphql`
- `/Users/davec/Work/openwarp/crates/graphql/src/api/ai.rs`
- `/Users/davec/Work/openwarp/crates/graphql/src/api/queries/get_conversation_usage.rs`
- `/Users/davec/Work/openwarp/crates/persistence/src/model.rs`

_Importance: 5 · Confidence: 1_
