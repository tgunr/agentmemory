---
type: CommandRun
title: Test compression endpoint via curl
description: Attempted to POST a test observation to the local compression service
resource: agentmemory://observation/obs_mwuti9nr_683e03b1f8b4
tags: ["REST API", "HTTP 405 Method Not Allowed", "AgentMemory compression", "compression endpoint", "commandrun"]
timestamp: 2026-11-24T14:56:31.335667+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A test command was executed to verify the AgentMemory compression API. The request failed with an HTTP 405 error, indicating that the POST method is not supported on the specified endpoint or the URL is incorrect.

## Facts
- Command attempted to retrieve AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Target endpoint: http://localhost:3111/agentmemory/compression
- The server returned an HTTP 405 Method Not Allowed error
- Request duration was approximately 0.0005 seconds

## Concepts
- REST API
- HTTP 405 Method Not Allowed
- AgentMemory compression
- compression endpoint

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
