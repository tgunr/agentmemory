---
type: FileRead
title: Read agentmemory action creation script
description: Python CLI that posts an agentmemory action to the REST API
resource: agentmemory://observation/obs_mt4j0hfo_7e9dcbc9deca
tags: ["Python CLI", "REST API client", "urllib.request", "environment configuration", "bearer authentication", "JSON API", "agentmemory", "fileread"]
timestamp: 2026-08-22T15:21:37.854463+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The script is a Python utility for creating agentmemory actions through a REST API. It supports command-line titles, interactive prompts, optional metadata, and optional bearer authentication via environment variables. It is relevant as a reusable CLI integration pattern for agentmemory actions.

## Facts
- Script path is /Users/davec/.hermes/scripts/action.py, 117 lines, 3117 bytes.
- It creates an agentmemory action by POSTing JSON to /agentmemory/actions using urllib.request, with a 15-second timeout.
- Default API base is http://localhost:3111, overridden by AGENTMEMORY_URL; optional AGENTMEMORY_SECRET adds a Bearer authorization header.
- It accepts a title as argv[1] or prompts for title, description, priority 1-10, project, and comma-separated tags; createdBy comes from USER, USERNAME, or unknown.
- Priority is omitted when it is the default 5; it prints the JSON response and exits 0 on success, 1 on failure, and 2 when title is missing.

## Concepts
- Python CLI
- REST API client
- urllib.request
- environment configuration
- bearer authentication
- JSON API
- agentmemory

## Files
- `/Users/davec/.hermes/scripts/action.py`

_Importance: 3 · Confidence: 1_
