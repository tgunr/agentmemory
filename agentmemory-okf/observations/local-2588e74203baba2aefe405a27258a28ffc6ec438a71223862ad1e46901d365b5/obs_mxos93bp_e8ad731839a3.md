---
type: CommandRun
title: Deploy Mailpit container via SSH
description: Running Mailpit using Podman on remote host
resource: agentmemory://observation/obs_mxos93bp_e8ad731839a3
tags: ["podman", "mailpit", "smtp testing", "remote container deployment", "commandrun"]
timestamp: 2026-12-15T14:14:28.885226+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to start a Mailpit container using Podman. The deployment was verified by querying the Mailpit API, confirming the service is running and accessible.

## Facts
- Deployed axllent/mailpit via podman on remote host 10.1.2.1
- Exposed ports: 1025 (SMTP) and 8025 (Web UI/API) on localhost
- Mailpit version is v1.35.1
- Database location: /tmp/mailpit-3539560719.db

## Concepts
- podman
- mailpit
- smtp testing
- remote container deployment

_Importance: 5 · Confidence: 1_
