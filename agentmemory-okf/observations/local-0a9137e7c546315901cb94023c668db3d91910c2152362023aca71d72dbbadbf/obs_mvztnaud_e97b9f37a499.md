---
type: CommandRun
title: FreePBX login attempt returns Invalid and Logout markers
description: curl POST to voip.polymicro.net/admin/config.php with admin credentials
resource: agentmemory://observation/obs_mvztnaud_e97b9f37a499
tags: ["HTTP authentication", "FreePBX", "curl cookie session", "credential testing", "VoIP administration panel", "commandrun"]
timestamp: 2026-11-02T22:19:34.691115+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 6
confidence: 1
---
# Summary

A login attempt was made against a FreePBX administration interface via curl POST to the config endpoint, using admin credentials and persistent cookies. The server returned HTTP 200 and the response HTML includes both "Invalid"/"invalid" markers and a "Logout" link, with the page title "FreePBX Administration". The presence of invalid credential markers suggests the authentication attempt did not succeed, or the page surface indicates invalid input despite returning the admin shell.

## Facts
- Working directory: /tmp/voipboot
- Target: http://192.168.88.230/admin/config.php with Host header voip.polymicro.net
- Method: POST with username=admin and a password credential using cookie file cj.txt
- HTTP response code: 200
- Response body contains: 1x "Invalid", 1x "Logout", 2x "invalid", 2x "logout"
- HTML title: "FreePBX Administration"
- Output saved to after.html; session cookies stored in cj.txt

## Concepts
- HTTP authentication
- FreePBX
- curl cookie session
- credential testing
- VoIP administration panel

## Files
- `/tmp/voipboot/cj.txt`
- `/tmp/voipboot/after.html`

_Importance: 6 · Confidence: 1_
