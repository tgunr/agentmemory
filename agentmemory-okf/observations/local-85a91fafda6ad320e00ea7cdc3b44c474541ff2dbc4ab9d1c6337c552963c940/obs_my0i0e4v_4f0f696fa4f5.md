---
type: CommandRun
title: Read two emails via himalaya: cron daily output and X login notice
description: Message 370042 shows netdata-updater apt failure; message 370032 output truncated
resource: agentmemory://observation/obs_my0i0e4v_4f0f696fa4f5
tags: ["apt signature verification", "SHA1 deprecation", "netdata-updater", "Debian trixie", "cron daily", "commandrun"]
timestamp: 2026-12-23T19:01:00.943227+00:00
source: agentmemory
session_id: local-85a91fafda6ad320e00ea7cdc3b44c474541ff2dbc4ab9d1c6337c552963c940
importance: 5
confidence: 1
---
# Summary

The command read two mailbox messages. The first is a cron daily report from the pve.polymicro.net host whose netdata-updater run failed to verify the LLVM apt repository signature because the signing key uses SHA1, which Debian's sqv now rejects as insecure. The second message (X login) was not visible due to output truncation.

## Facts
- Email 370042 is a cron daily report from Cron Daemon davec@carltontc.com to root@pve.polymicro.net dated Wed, 23 Dec 2026 06:34:48 -0600
- Subject: Cron <root@pve> test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }
- netdata-updater.sh checked native packages and found them still published for the platform
- apt update failed signature verification for https://apt.llvm.org/trixie llvm-toolchain-trixie-20 InRelease
- sqv error: signing key 6084F3CF814B57C1CF12EFD515CF4D18AF4F7421 is not bound because SHA1 is not considered secure since 2026-02-01T00:00:00Z
- Repository is Debian trixie (pve.polymicro.net); old index files used after failed fetch
- Output was truncated before showing the X login email (message 370032) content

## Concepts
- apt signature verification
- SHA1 deprecation
- netdata-updater
- Debian trixie
- cron daily

_Importance: 5 · Confidence: 1_
