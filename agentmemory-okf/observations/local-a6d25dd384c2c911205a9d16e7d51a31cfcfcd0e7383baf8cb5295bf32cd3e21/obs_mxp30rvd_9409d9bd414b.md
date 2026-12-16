---
type: CommandRun
title: Inspect Mail Configuration and Postfix Status
description: Remote SSH command to audit environment variables and Postfix settings
resource: agentmemory://observation/obs_mxp30rvd_9409d9bd414b
tags: ["Postfix relayhost", "SMTP SASL authentication", "environment variables", "mail delivery logs", "Postfix configuration", "commandrun"]
timestamp: 2026-12-15T19:15:56.569330+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to investigate the email configuration. The results show that while SMTP settings are present in .htaccess, they are commented out, and the system-wide Postfix service is successfully relaying mail through Gmail.

## Facts
- Apache/PHP environment variables for CC_SMTP are commented out in /alpha/sites/cc/.htaccess
- Postfix is configured to use [smtp.gmail.com]:587 as a relayhost
- Postfix uses SASL authentication with maps located at /var/lib/postfix-gmail/sasl_passwd
- Postfix logs show successful mail delivery via Gmail relay (status=sent 250 2.0.0 OK)
- The system hostname is pve.polymicro.net

## Concepts
- Postfix relayhost
- SMTP SASL authentication
- environment variables
- mail delivery logs
- Postfix configuration

## Files
- `/alpha/sites/cc/.htaccess`
- `/etc/postfix/main.cf`
- `/var/lib/postfix-gmail/sasl_passwd`

_Importance: 5 · Confidence: 1_
