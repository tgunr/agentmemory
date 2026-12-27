---
type: CommandRun
title: Cleaned nondet verify job and checked Hermes Python tools environment
description: Verified tool interpreter has pip but no PyYAML; webui remains down with HTTP 503
resource: agentmemory://observation/obs_muuutwb0_8d8adcbaf68f
tags: ["launchctl", "PyYAML missing dependency", "service health check", "commandrun"]
timestamp: 2026-10-05T06:14:08.841598+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The command removed the nondeterministic verification launch job and confirmed the Hermes tools Python environment only has pip, lacking PyYAML. It also showed the webui service remains unavailable, with the watchdog not running and the public endpoint returning 503.

## Facts
- Booted out local.hermes.verify.nondet; no local.hermes.verify jobs remain.
- Tools site-packages contains only README.txt, pip, and pip-26.2.1.dist-info; no yaml/PyYAML package.
- Interpreter /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.14 exists and is executable.
- ai.hermes.webui is not running with status 1; ai.hermes.webui-watchdog has no process and status 0.
- Public endpoint https://hermes.polymicro.net/ returns HTTP 503.

## Concepts
- launchctl
- PyYAML missing dependency
- service health check

_Importance: 5 · Confidence: 1_
