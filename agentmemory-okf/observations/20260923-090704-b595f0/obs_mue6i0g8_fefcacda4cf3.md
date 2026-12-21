---
type: CommandRun
title: Enumerated macOS Library directories for mail/devon/spark app containers
description: Terminal find command searched Containers, Application Scripts, and Group Containers
resource: agentmemory://observation/obs_mue6i0g8_fefcacda4cf3
tags: ["macOS App Sandbox containers", "Library Application Scripts", "Group Containers", "アプリサンドボックスコンテナ", "commandrun"]
timestamp: 2026-09-23T14:08:44.739061+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 3
confidence: 1
---
# Summary

A terminal find command enumerated macOS sandbox containers, application scripts, and group containers matching mail, devon, or spark patterns. The results reveal installed applications including Apple Mail, Devon Think/Sphere/AgentPro, Vectric Spark, and third-party mail clients, providing an inventory of relevant app sandbox directories for user davec.

## Facts
- Command searched ~/Library/Containers, ~/Library/Application Scripts, ~/Library/Group Containers with maxdepth 4 for directories matching *mail*, *devon*, or *spark*
- Found Apple Mail containers: com.apple.mail, com.apple.mail.SpotlightIndexExtension, com.apple.MailCacheDelete, com.apple.mail.MailNotificationContentExtension, com.apple.MailShareExtension, and related extensions
- Found Devon Technologies containers: com.devon-technologies.think, .sphere, .agentpro, .clipper, .share, .get, plus Application Scripts for 679S2QUWR8.devon-technologies.sphere and agentpro
- Found Vectric Spark containers: com.vectric.spark.v1.0.Preview and .Thumbnail
- Found third-party mail apps: com.rockysandstudio.DeskApp-for-Gmail, com.parallels.desktop.appstore.ParallelsMail
- Group Containers found: group.com.apple.mail, com.apple.MailPersonaStorage, 679S2QUWR8.devon-technologies.sphere, 679S2QUWR8.devon-technologies.agentpro
- Command completed with exit code 0 and no errors
- User home directory is /Users/davec

## Concepts
- macOS App Sandbox containers
- Library Application Scripts
- Group Containers
- アプリサンドボックスコンテナ

## Files
- `/Users/davec/Library/Containers`
- `/Users/davec/Library/Application Scripts`
- `/Users/davec/Library/Group Containers`

_Importance: 3 · Confidence: 1_
