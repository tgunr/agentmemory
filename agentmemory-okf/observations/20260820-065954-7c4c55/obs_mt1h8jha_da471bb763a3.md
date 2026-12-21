---
type: CommandRun
title: GitHub API list repos for org OpenWarp returns 404
description: curl | python3 query of /orgs/OpenWarp/repos failed with Not Found
resource: agentmemory://observation/obs_mt1h8jha_da471bb763a3
tags: ["GitHub REST API", "organization repositories endpoint", "HTTP 404 Not Found", "curl | python3 pipe to interpreter", "smart approval / security scan", "JSON parsing with python3", "commandrun"]
timestamp: 2026-08-20T12:08:35.994049+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 2
confidence: 1
---
# Summary

The agent attempted to enumerate repositories in the GitHub organization "OpenWarp" by curling the public org repos API and parsing the JSON inline with python3. The API returned HTTP 404 "Not Found", indicating the organization name is incorrect, renamed, deleted, or private/inaccessible without authentication. The command was auto-approved despite a high-severity security warning about piping curl output directly to a Python interpreter.

## Facts
- Command: curl -s "https://api.github.com/orgs/OpenWarp/repos" piped into a python3 JSON parser script
- API response: {"message": "Not Found", "documentation_url": "https://docs.github.com/rest/repos/repos#list-organization-repositories", "status": "404"}
- The script's dict branch printed the error response truncated to 500 chars; exit_code was 0 despite the 404
- GitHub org "OpenWarp" does not exist or is not accessible via the public unauthenticated API (404 on org repositories endpoint)
- Command was flagged by security scan as [HIGH] "Pipe to interpreter: curl | python3" (downloaded content executed without inspection) and auto-approved by smart approval
- Recommended safer alternatives cited: tirith run / vet (https://getvet.sh)
- Timeout was 15 seconds; no error field returned

## Concepts
- GitHub REST API
- organization repositories endpoint
- HTTP 404 Not Found
- curl | python3 pipe to interpreter
- smart approval / security scan
- JSON parsing with python3

_Importance: 2 · Confidence: 1_
