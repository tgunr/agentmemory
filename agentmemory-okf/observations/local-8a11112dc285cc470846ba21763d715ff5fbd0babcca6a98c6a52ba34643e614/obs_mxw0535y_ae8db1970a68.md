---
type: CommandRun
title: Explored i18n translation structure for menuSetActive and session keys
description: Ran grep in ~/.hermes/hermes-agent/apps/desktop/src/i18n to locate active/session translation keys across locales
resource: agentmemory://observation/obs_mxw0535y_ae8db1970a68
tags: ["i18n / internationalization / 国际化", "translation keys / locale files / 语言文件", "menuSetActive", "newSessionIn / newSessionInProject", "commandrun"]
timestamp: 2026-12-20T15:29:42.214037+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A terminal command enumerated English i18n files and searched for menuSetActive and newSessionIn translation keys across locale files. The results show menuSetActive is localized in projects.ts for Arabic, German, English, Spanish, French, Japanese, Russian, Chinese, and Traditional Chinese, while newSessionIn/newSessionInProject live in the primary per-language files. This maps the i18n structure for active-menu and session-creation strings.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop/src/i18n
- English locale files follow en_*.ts naming plus en.ts as the base English file
- menuSetActive key appears in projects.ts across locales: en='Set active', ar='تعيين كنشط', de='Als aktiv festlegen', es='Establecer activo', fr='Définir comme actif', ja='アクティブに設定', ru='Сделать активным', zh='设为活动', zh-hant='設為使用中'
- menuSetActive type declared as string in types_projects.ts:30
- newSessionIn (label) and newSessionInProject (project) keys exist in main locale files (de.ts, es.ts) and en_projects.ts

## Concepts
- i18n / internationalization / 国际化
- translation keys / locale files / 语言文件
- menuSetActive
- newSessionIn / newSessionInProject

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en_projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/types_projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/de.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/es.ts`

_Importance: 5 · Confidence: 1_
