---
type: CommandRun
title: Test TLS connection to Gmail IMAP
description: Running a Node.js script to attempt a secure connection to imap.gmail.com
resource: agentmemory://observation/obs_mxo8ylsa_dfba9e80a9eb
tags: ["TLS handshake", "IMAP", "Node.js tls module", "network connectivity testing", "commandrun"]
timestamp: 2026-12-15T05:14:26.890184+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

A Node.js one-liner was executed to test connectivity and TLS handshake capability with Gmail's IMAP server on port 993. The connection attempt timed out before the secure connection could be established or data received.

## Facts
- Command used `tls.connect(993, 'imap.gmail.com')`
- The command was wrapped in a `timeout 20` shell command
- The script outputted "start" but failed to reach "secure" or receive data
- The exit code `EXIT:124` indicates the shell `timeout` command terminated the process

## Concepts
- TLS handshake
- IMAP
- Node.js tls module
- network connectivity testing

_Importance: 3 · Confidence: 1_
