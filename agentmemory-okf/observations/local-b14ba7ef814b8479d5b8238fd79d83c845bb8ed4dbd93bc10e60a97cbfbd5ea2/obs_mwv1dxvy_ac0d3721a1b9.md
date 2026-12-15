---
type: Error
title: Compression retry command failed
description: Terminal command execution error via curl and python processing
resource: agentmemory://observation/obs_mwv1dxvy_ac0d3721a1b9
tags: ["JSON parsing error", "curl output formatting", "memory compression", "agentmemory", "error"]
timestamp: 2026-11-24T18:37:06.382341+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

An attempt to trigger memory compression retry via the local agentmemory service failed because the shell pipeline produced non-JSON output (curl metadata) that broke the subsequent Python JSON parser. This prevented the agent from verifying the success of the compression operation.

## Facts
- The command attempted to trigger a compression retry via a POST request to http://localhost:3111/agentmemory/compression/retry
- The command used a python one-liner to parse the JSON response from the curl output
- The python script failed with a `json.decoder.JSONDecodeError: Extra data`
- The error was caused by the curl command appending HTTP status and timing information (e.g., "HTTP 200 in 0.1s") after the JSON body, making the combined output invalid JSON

## Concepts
- JSON parsing error
- curl output formatting
- memory compression
- agentmemory

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
