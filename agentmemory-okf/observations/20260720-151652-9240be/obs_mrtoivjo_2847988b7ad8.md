---
type: CommandRun
title: Probed agentmemory summary endpoints, all returned empty
description: Terminal curl probe of localhost:3111 /agentmemory/* summary routes using Bearer auth from local .env
resource: agentmemory://observation/obs_mrtoivjo_2847988b7ad8
tags: ["agentmemory API", "Bearer token authentication", "endpoint probing with curl", "memory summarization", "localhost local server", "commandrun"]
timestamp: 2026-07-20T20:30:43.761247+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check whether the local agentmemory server exposes memory summarization data by hitting four candidate summary routes with a bearer token from the local .env file. All requests returned empty bodies, so the probe was inconclusive — either the routes are wrong, the server is not running, or summarization is unavailable. This matters because it determines whether memory summaries can be retrieved for context.

## Facts
- Base URL used: http://127.0.0.1:3111 with /agentmemory/ prefix
- Auth header: Authorization: Bearer token read from AGENTMEMORY_SECRET in /Users/davec/.agentmemory/.env
- Endpoints probed with ?limit=3: summary, summaries, session/summaries, consolidate/summaries
- Every endpoint returned an empty response body; curl exit code 0 with no error output

## Concepts
- agentmemory API
- Bearer token authentication
- endpoint probing with curl
- memory summarization
- localhost local server

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
