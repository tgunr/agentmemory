---
type: CommandRun
title: Queried agentmemory sessions API listing 10686 sessions
description: Terminal curl request to localhost:3111/agentmemory/sessions with bearer auth
resource: agentmemory://observation/obs_mxugn7k8_d9361f02d420
tags: ["agentmemory sessions API", "curl HTTP request", "JSON parsing", "secret management from .env", "commandrun"]
timestamp: 2026-12-19T13:36:09.224400+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to list agentmemory sessions via a local API endpoint, authenticating with a secret read from an env file. The response showed over ten thousand sessions, with the first five all in completed status and varying observation counts. This is a read-only data retrieval operation that provides insight into session volume and status distribution.

## Facts
- Command queried http://127.0.0.1:3111/agentmemory/sessions using AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env
- API returned 10686 total sessions; first 5 displayed with id, status, observationCount
- Sample sessions: cb731076e754 (completed, 4 obs), need4ecd6b94e (completed, 1 obs), 4afa7bb58641 (completed, 1 obs), ses_1784221098_89885 (completed, 0 obs), ses_1784221317_94389 (completed, 0 obs)
- Command completed in 3498ms with exit code 0 and no error; auto-approved via saved 'always' approval

## Concepts
- agentmemory sessions API
- curl HTTP request
- JSON parsing
- secret management from .env

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
