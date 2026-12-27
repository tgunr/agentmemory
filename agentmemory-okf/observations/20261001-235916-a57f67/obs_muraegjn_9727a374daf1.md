---
type: Search
title: Search for HERMES_DUMP_REQUESTS in .env denied
description: Access denied to Hermes credential store
resource: agentmemory://observation/obs_muraegjn_9727a374daf1
tags: ["Hermes credential store", "environment variables", "search"]
timestamp: 2026-10-02T18:18:57.729549+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

A search for the environment variable HERMES_DUMP_REQUESTS in the Hermes credential store .env file was blocked by a defense-in-depth access restriction. The file is consumed internally by provider tools; direct reads are disallowed.

## Facts
- Search attempted in /Users/davec/.hermes/.env for pattern HERMES_DUMP_REQUESTS
- Access denied: .env is a Hermes credential store and cannot be read directly
- Defense-in-depth restriction; terminal tool can still bypass

## Concepts
- Hermes credential store
- environment variables

## Files
- `/Users/davec/.hermes/.env`

_Importance: 2 · Confidence: 1_
