---
type: Search
title: Grep gateway dir for conflict markers and RuntimeStoreError
description: PostToolUse hook logged a grep over the hermes-agent gateway path
resource: agentmemory://observation/obs_mwwb3q8n_43ff7b6c42df
tags: ["grep search", "merge conflict markers", "RuntimeStoreError", "hermes-agent gateway", "PostToolUse hook", "search"]
timestamp: 2026-11-25T15:56:52.247Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 2
confidence: 1
---
# Summary

A grep search was run against the hermes-agent gateway directory to detect unresolved git merge conflict markers and references to RuntimeStoreError. This is a pre-commit/sanity-check style scan for merge artifacts and a known runtime error type.

## Facts
- Tool: grep
- Operation: search
- Path: /Users/davec/.hermes/hermes-agent/gateway
- Pattern: ^(<<<<<<<|=======|>>>>>>>)|RuntimeStoreError
- callID: call_oQxHqYBzL7kyDaLB1ZyRWCK5
- Triggered via PostToolUse hook at 2026-11-25T15:56:52.247Z

## Concepts
- grep search
- merge conflict markers
- RuntimeStoreError
- hermes-agent gateway
- PostToolUse hook

## Files
- `/Users/davec/.hermes/hermes-agent/gateway`

_Importance: 2 · Confidence: 1_
