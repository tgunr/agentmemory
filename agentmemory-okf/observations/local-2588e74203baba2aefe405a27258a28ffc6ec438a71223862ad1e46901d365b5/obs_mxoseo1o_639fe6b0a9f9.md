---
type: CommandRun
title: Test password reset email delivery
description: SSH command to trigger forgot-password and check mail logs
resource: agentmemory://observation/obs_mxoseo1o_639fe6b0a9f9
tags: ["RFC 5322 compliance", "SMTP bounce", "Postfix mail logs", "Multiple To headers", "commandrun"]
timestamp: 2026-12-15T14:18:49.020892+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

The user attempted to verify the password reset flow by triggering an email and inspecting the local mail logs via SSH. The email was successfully sent by the application but was bounced by Gmail's SMTP server because the generated message violates RFC 5322 by containing multiple To headers.

## Facts
- Triggered a POST request to https://carltoncrafted.com/auth/forgot-password for admin@carltontc.com
- Postfix log shows email delivery failed with status 550-5.7.1
- Gmail rejected the message because it is not RFC 5322 compliant due to multiple "To" headers
- Error: "This message is not RFC 5322 compliant. There are multiple To headers."

## Concepts
- RFC 5322 compliance
- SMTP bounce
- Postfix mail logs
- Multiple To headers

## Files
- `/var/log/mail.log`

_Importance: 6 · Confidence: 1_
