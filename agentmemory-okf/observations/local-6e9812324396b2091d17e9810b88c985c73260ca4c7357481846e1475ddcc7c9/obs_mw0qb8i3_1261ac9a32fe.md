---
type: CommandRun
title: Query Asterisk SIP configuration via SSH
description: Inspecting PJSIP endpoint settings in MySQL
resource: agentmemory://observation/obs_mw0qb8i3_1261ac9a32fe
tags: ["Asterisk PJSIP", "SIP endpoint configuration", "MySQL database query", "chan_pjsip", "commandrun"]
timestamp: 2026-11-03T13:33:59.109211+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 6
confidence: 1
---
# Summary

The command remotely queried the Asterisk database to extract SIP endpoint configurations for users 100 and 101. This reveals critical connection parameters including context, mailbox routing, and authentication secrets.

## Facts
- Connected to 192.168.88.230 via SSH
- Database: asterisk, Table: sip
- Endpoint 100 configuration: context=from-internal, mailbox=100@device, [REDACTED_SECRET]
- Endpoint 101 configuration: context=from-internal, mailbox=101@device, [REDACTED_SECRET]
- Driver used: chan_pjsip

## Concepts
- Asterisk PJSIP
- SIP endpoint configuration
- MySQL database query
- chan_pjsip

_Importance: 6 · Confidence: 1_
