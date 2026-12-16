---
type: CommandRun
title: Check network ports and pull Mailpit image via SSH
description: Remote host 10.1.2.1 environment check and container image preparation
resource: agentmemory://observation/obs_mxos8vml_d29bc1eea32c
tags: ["network port scanning", "podman", "Mailpit", "SSH remote execution", "commandrun"]
timestamp: 2026-12-15T14:14:18.909966+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 4
confidence: 1
---
# Summary

The agent performed a remote check on host 10.1.2.1 to verify if mail-related ports were available. Finding them free, it proceeded to pull the Mailpit image using podman to prepare for mail testing services.

## Facts
- Ports 1025 and 8025 are currently free on host 10.1.2.1
- Successfully pulled docker.io/axllent/mailpit image via podman
- Image digest: 5ad1749a748c420701764e9b4e3a319b4fe099ec3ec734849278a6c7ab41e11f

## Concepts
- network port scanning
- podman
- Mailpit
- SSH remote execution

_Importance: 4 · Confidence: 1_
