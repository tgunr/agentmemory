---
type: Error
title: Code execution blocked by security policy
description: Attempted arbitrary Python execution via execute_code
resource: agentmemory://observation/obs_mtro4g6k_d80777dca9f0
tags: ["security policy", "arbitrary code execution", "subprocess bypass", "tool security", "error"]
timestamp: 2026-09-07T20:03:22.981989+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_150033
importance: 5
confidence: 1
---
# Summary

An attempt was made to execute a Python script using hermes_tools to prepare for a mail check. The system blocked the execution due to security restrictions regarding arbitrary code and subprocess potential.

## Facts
- The execute_code tool was blocked to prevent unauthorized subprocess calls.
- The error message indicates that arbitrary local Python execution bypasses shell-string approval checks.
- Security policy suggests using normal tools or configuring approvals.cron_mode for trusted profiles.

## Concepts
- security policy
- arbitrary code execution
- subprocess bypass
- tool security

_Importance: 5 · Confidence: 1_
