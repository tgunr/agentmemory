---
type: CommandRun
title: List recent inbox messages
description: Parsed email metadata from /tmp/hermes-inbox-50.json
resource: agentmemory://observation/obs_mtehd88c_d6d6efaf89f4
tags: ["email parsing", "JSON data processing", "CI/CD failure notifications", "system monitoring alerts", "commandrun"]
timestamp: 2026-08-29T14:33:14.981388+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 2
confidence: 1
---
# Summary

The user executed a Python script via terminal to format and display recent emails from a JSON inbox file. This provides an overview of recent communications, including system alerts and CI/CD failures.

## Facts
- Parsed 17 email entries from a local JSON file.
- Identified unseen messages using the 'flags' field.
- Includes alerts from Netdata Cloud regarding APC UPS warnings.
- Includes CI/CD failure notifications from Dave Carlton regarding [tgunr/hermes-agent] and [tgunr/warp].

## Concepts
- email parsing
- JSON data processing
- CI/CD failure notifications
- system monitoring alerts

## Files
- `/tmp/hermes-inbox-50.json`

_Importance: 2 · Confidence: 1_
