---
type: CommandRun
title: Read two emails via himalaya CLI (Chase payment alert, USAA biometric enrollment)
description: Cron task reading emails 370222 and 370234 with himalaya message read
resource: agentmemory://observation/obs_my3aqur9_ac17eb0e8ea8
tags: ["himalaya email CLI", "cron job", "email reading", "commandrun"]
timestamp: 2026-12-25T18:00:57.141391+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command used the himalaya CLI to read two emails from the default account. The first was a Chase alert about a scheduled Amazon Visa automatic payment; the second was a USAA security notification about biometric quick logon enrollment on a mobile device. Both emails were retrieved without errors.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 370222 --account default and 370234 --account default, output piped through head -20
- Email 370222: From Chase (no.reply.alerts@chase.com), Subject: Your Amazon Visa automatic payment is scheduled, dated Fri, 25 Dec 2026 13:13:52 +0000
- Email 370234: From USAA (USAA.customer.service@protect.usaa.com), Subject: USAA Biometric Enrolled for Mobile Device, dated Fri, 25 Dec 2026 15:01:19 +0000
- USAA email reports biometric quick logon enrolled on December 25, 2026 at 9:01 AM CT for account ending in 3304
- Command completed successfully: exit_code 0, error null, duration 2157ms
- Task ID: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184

## Concepts
- himalaya email CLI
- cron job
- email reading

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
