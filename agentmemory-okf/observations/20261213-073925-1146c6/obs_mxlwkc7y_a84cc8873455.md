---
type: Observation
title: Viewed hermes-cron-jobs skill documentation
description: skill_view tool retrieved cron job diagnosis and repair guide
resource: agentmemory://observation/obs_mxlwkc7y_a84cc8873455
tags: ["cron job troubleshooting", "Hermes cron jobs", "no_agent configuration", "gateway decoupling", "observation"]
timestamp: 2026-12-13T13:51:53.566989+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the hermes-cron-jobs skill documentation, which provides a complete guide for diagnosing and repairing failed Hermes cron jobs. The content covers diagnostic commands, artifact locations, gateway checks, and remediation including decoupling jobs from the gateway via no_agent: true. This matters because it establishes the troubleshooting runbook for cron job failures in the Hermes system.

## Facts
- Skill name: hermes-cron-jobs, version 1.0.0, author: systems, license: MIT
- Tags: cron, hermes, troubleshooting
- Diagnosis uses cronjob_manage action=list to read last_status, last_error, last_delivery_error, last_fire_error, next_run_at
- Failure artifacts located at ~/.hermes/profiles/<profile>/cron/output/<job_id>/<timestamp>.md
- Fix pattern: set no_agent: true on self-contained jobs to decouple from gateway and run scripts directly
- Gateway outages affect deliver platform targets but not script's own side effects like email via himalaya
- Pitfall: osascript display alert fails from SSH/desktop-ssh with No user interaction allowed (-1713)
- Pitfall: wall(1) hangs waiting for input when run as root on macOS 27
- Task ID: 960fed47-c059-4fd5-9d95-b1c928320021, duration: 53ms, status: ok

## Concepts
- cron job troubleshooting
- Hermes cron jobs
- no_agent configuration
- gateway decoupling

## Files
- `~/.hermes/profiles/<profile>/cron/output/<job_id>/<timestamp>.md`
- `logs/errors.log`
- `logs/agent.log`

_Importance: 5 · Confidence: 1_
