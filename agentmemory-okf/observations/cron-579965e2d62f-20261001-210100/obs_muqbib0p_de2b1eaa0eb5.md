---
type: Error
title: Terminal command blocked by security scan
description: Security policy prevents piping curl output to python3
resource: agentmemory://observation/obs_muqbib0p_de2b1eaa0eb5
tags: ["security policy", "remote code execution prevention", "command piping", "error"]
timestamp: 2026-10-02T02:02:10.631059+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261001_210100
importance: 5
confidence: 1
---
# Summary

An attempt was made to execute a one-liner that fetches JSON weather data and processes it with Python. The command was intercepted and blocked by a security policy designed to prevent remote code execution via pipes.

## Facts
- Command attempted to fetch weather data from wttr.in and pipe directly into a python3 interpreter.
- The security scanner blocked the execution because the content from the URL is uninspected before execution.
- Error suggests using `tirith check` or downloading to a private location before inspection.

## Concepts
- security policy
- remote code execution prevention
- command piping

_Importance: 5 · Confidence: 1_
