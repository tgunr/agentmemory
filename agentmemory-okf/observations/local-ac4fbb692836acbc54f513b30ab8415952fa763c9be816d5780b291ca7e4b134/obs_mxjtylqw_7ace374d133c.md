---
type: Error
title: execute_code blocked in unattended cron session
description: Security policy violation during automated task execution
resource: agentmemory://observation/obs_mxjtylqw_7ace374d133c
tags: ["security policy", "unattended session", "cron mode approvals", "subprocess restriction", "error"]
timestamp: 2026-12-12T03:03:27.896239+00:00
source: agentmemory
session_id: local-ac4fbb692836acbc54f513b30ab8415952fa763c9be816d5780b291ca7e4b134
importance: 7
confidence: 1
---
# Summary

An automated cron job attempted to use execute_code to run a curl command through a Python subprocess. The system blocked this action because arbitrary code execution is restricted in unattended sessions to prevent unapproved subprocess calls.

## Facts
- The tool call attempted to run arbitrary Python code using a terminal subprocess via hermes_tools
- The attempt was blocked by the system security policy for unattended/cron sessions
- The code was trying to fetch weather data from open-meteo.com via curl
- Security policy requires setting approvals.cron_mode or using standard tools instead of execute_code in cron environments

## Concepts
- security policy
- unattended session
- cron mode approvals
- subprocess restriction

_Importance: 7 · Confidence: 1_
