---
type: CommandRun
title: GitHub API lookup: zerx-lab/warp redirects to zerx-lab/zap (fork of warpdotdev/warp)
description: Investigating repo lineage of zerx-lab/warp, OpenWarp org, and zerx-lab/openwarp
resource: agentmemory://observation/obs_mt1h8dem_a4cfb48af1b3
tags: ["GitHub API repo redirect / repository ID resolution", "fork lineage and upstream parent repo", "curl with -L and url_effective", "pipe to interpreter security warning", "terminal emulator fork", "local-first AI agent terminal", "commandrun"]
timestamp: 2026-08-20T12:08:28.122702+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 5
confidence: 1
---
# Summary

The agent used the GitHub API to resolve the identity and ancestry of zerx-lab/warp, discovering it redirects to repository ID 1224090635, now named zerx-lab/zap — a fork of warpdotdev/warp described as an "open, local-first terminal with first-class AI and agent support." Two follow-up probes failed: the OpenWarp org repo listing returned an error object (causing a python TypeError-ish AttributeError while iterating), and zerx-lab/openwarp does not exist (404). This establishes the repo lineage for the terminal project being investigated.

## Facts
- api.github.com/repos/zerx-lab/warp redirects (via 301) to https://api.github.com/repositories/1224090635
- The repo has been renamed: html_url is https://github.com/zerx-lab/zap
- zerx-lab/zap is fork=True with parent warpdotdev/warp
- Description: "Zap is an open, local-first terminal with first-class AI and agent support."
- https://api.github.com/orgs/OpenWarp/repos returned a non-list payload (likely an error object); the python loop failed with AttributeError: 'str' object has no attribute 'get', because iterating the dict yielded keys as strings
- https://api.github.com/repos/zerx-lab/openwarp returns 404 "Not Found"
- Command exited with code 0 despite the python traceback; approval flagged HIGH for curl/cat piped into python3 (auto-approved by smart approval)

## Concepts
- GitHub API repo redirect / repository ID resolution
- fork lineage and upstream parent repo
- curl with -L and url_effective
- pipe to interpreter security warning
- terminal emulator fork
- local-first AI agent terminal

## Files
- `/tmp/warp_info.json`

_Importance: 5 · Confidence: 1_
