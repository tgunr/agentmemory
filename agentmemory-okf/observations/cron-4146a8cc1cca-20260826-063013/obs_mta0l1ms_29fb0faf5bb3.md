---
type: FileRead
title: Read Email Platform Plugin Configuration
description: Inspection of plugin.yaml for email platform requirements
resource: agentmemory://observation/obs_mta0l1ms_29fb0faf5bb3
tags: ["plugin configuration", "IMAP/SMTP email adapter", "YAML configuration", "environment variables", "fileread"]
timestamp: 2026-08-26T11:32:21.506146+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 3
confidence: 1
---
# Summary

The content of the email platform plugin configuration was retrieved. This file defines the necessary environment variables and operational behavior for the email gateway adapter.

## Facts
- Plugin name: email-platform
- Functionality: Polls IMAP mailbox for inbound messages and replies via SMTP
- Required environment variables: EMAIL_ADDRESS, EMAIL_PASSWORD, EMAIL_SMTP_HOST
- Optional environment variables: EMAIL_SMTP_PORT, EMAIL_IMAP_HOST, EMAIL_ALLOWED_USERS, EMAIL_HOME_ADDRESS

## Concepts
- plugin configuration
- IMAP/SMTP email adapter
- YAML configuration
- environment variables

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/email/plugin.yaml`

_Importance: 3 · Confidence: 1_
