---
type: file_write
title: Create email delivery script
description: Writing cc-deliver.py to workspace
resource: agentmemory://observation/obs_mxosj8c2_e1b6235cb36b
tags: ["SMTP relay", "Gmail SMTP", "Python email parsing", "environment variable management", "file_write"]
timestamp: 2026-12-15T14:22:21.938112+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

A Python script was created to deliver composed .eml files through the Google Workspace SMTP relay. The script handles environment variable parsing for credentials and ensures the 'From' header is correctly set for relay acceptance.

## Facts
- Script uses SMTP relay via smtp.gmail.com:587
- Authenticates using GMAIL_APP_PW retrieved from ~/.hermes/.env
- Modifies the 'From' header of an input .eml file to match the authenticated account
- Target account is davec@carltontc.com

## Concepts
- SMTP relay
- Gmail SMTP
- Python email parsing
- environment variable management

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/cc-deliver.py`

_Importance: 5 · Confidence: 1_
