---
type: CommandRun
title: SMTP Authentication Probe
description: Testing Gmail SMTP connectivity and credentials
resource: agentmemory://observation/obs_mxowlcgf_c353bd25c9ae
tags: ["SMTP authentication", "Gmail App Password", "STARTTLS", "smtplib", "commandrun"]
timestamp: 2026-12-15T16:15:59.055468+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

A Python script was executed to verify if the Gmail App Password stored in the environment configuration allows successful SMTP authentication. The probe returned AUTH_PROBE_OK, confirming the credentials and network path are functional.

## Facts
- Command successfully authenticated using credentials from ~/.hermes/.env
- SMTP server: smtp.gmail.com via port 587
- Auth mechanisms supported: LOGIN, PLAIN, XOAUTH2, etc.
- The password retrieved was 16 characters long

## Concepts
- SMTP authentication
- Gmail App Password
- STARTTLS
- smtplib

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
