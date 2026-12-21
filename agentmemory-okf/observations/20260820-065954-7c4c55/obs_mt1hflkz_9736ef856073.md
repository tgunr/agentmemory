---
type: CommandRun
title: Checked GitHub stats for jjhiza/OpenWarp and zerx-lab/zap
description: Ran curl | python3 to fetch repo metadata via GitHub API; flagged by security scan and auto-approved
resource: agentmemory://observation/obs_mt1hflkz_9736ef856073
tags: ["GitHub API repository stats", "curl | python3 security risk", "repo activity monitoring", "commandrun"]
timestamp: 2026-08-20T12:14:05.312765+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 2
confidence: 1
---
# Summary

A shell loop queried the GitHub API for two repositories and printed stars, forks, issues, subscribers, license, and timestamps. zerx-lab/zap is active with 2047 stars, while jjhiza/OpenWarp shows no activity or engagement. The curl | python3 pattern triggered a security warning about unverified interpreter piping.

## Facts
- jjhiza/OpenWarp: 0 stars, 0 forks, 0 open issues, 0 subscribers, AGPL-3.0 license, last updated 2026-04-28T23:33:20Z
- zerx-lab/zap: 2047 stars, 169 forks, 25 open issues, 10 subscribers, AGPL-3.0 license, last updated 2026-08-20T08:23:57Z, last pushed 2026-07-10T08:49:30Z
- Command was flagged [HIGH] by security scan for piping curl output directly to python3 interpreter, then auto-approved
- Exit code 0, no errors

## Concepts
- GitHub API repository stats
- curl | python3 security risk
- repo activity monitoring

_Importance: 2 · Confidence: 1_
