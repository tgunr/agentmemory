---
type: CommandRun
title: Checked Apache logs for api/add-all requests
description: SSH diagnostics on remote host found 5 POST requests to /apple-all/api/add-all
resource: agentmemory://observation/obs_mx90foss_74d6121fbffa
tags: ["Apache access log", "SSH remote command execution", "HTTP 500 and 404 errors", "api/add-all endpoint", "commandrun"]
timestamp: 2026-12-04T13:19:14.764903+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

A remote Apache access-log check revealed repeated POST requests to /apple-all/api/add-all, mostly returning HTTP 500 with one HTTP 404. This indicates client/API failures or routing issues around the add-all endpoint that likely need further server-side investigation.

## Facts
- Command used ssh -o ConnectTimeout=10 root@10.1.2.1 to grep /var/log/apache2/access.log for api/add-all.
- The grep count was 5.
- All 5 logged requests were POST /apple-all/api/add-all from IP 146.70.17.62 with referrer https://pve.polymicro.net/apple-all/ and a Safari user agent.
- Statuses were 500 at 06:12:21, 404 at 06:13:59, 500 at 06:16:25, 500 at 06:19:56, and 500 at 06:20:47 (Apache log times in -0600).
- Response sizes were 5514, 5555, 5514, 5513, and 5513 bytes respectively.

## Concepts
- Apache access log
- SSH remote command execution
- HTTP 500 and 404 errors
- api/add-all endpoint

## Files
- `/var/log/apache2/access.log`

_Importance: 4 · Confidence: 1_
