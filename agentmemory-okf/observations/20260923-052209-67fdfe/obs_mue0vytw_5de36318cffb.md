---
type: CommandRun
title: Checked bw whois tool location and version
description: Verified bw binary path and ran bw status command
resource: agentmemory://observation/obs_mue0vytw_5de36318cffb
tags: ["whois client", "command-line tool verification", "commandrun"]
timestamp: 2026-09-23T11:31:38.127702+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

Verified the bw whois client tool is installed and accessible at /Users/davec/bin/bw. The bw status command executed successfully against whois.crsnic.net but returned no match, which is expected since bw is a domain whois lookup tool rather than a service status utility.

## Facts
- bw binary is located at /Users/davec/bin/bw
- bw is version 3.4 by Bill Weinman (http://whois.bw.org/)
- Command exit code was 0
- bw status query to whois.crsnic.net returned "No match for STATUS"

## Concepts
- whois client
- command-line tool verification

## Files
- `/Users/davec/bin/bw`

_Importance: 3 · Confidence: 1_
