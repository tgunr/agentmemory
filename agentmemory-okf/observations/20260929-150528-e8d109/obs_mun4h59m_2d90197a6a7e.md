---
type: Error
title: Failed patch to en.ts i18n file
description: Attempted to add projectSwitcher section after installDeviceConfirm block
resource: agentmemory://observation/obs_mun4h59m_2d90197a6a7e
tags: ["i18n translation file", "patch string replacement", "English localization", "error"]
timestamp: 2026-09-29T20:22:00.677004+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A patch edit to the English i18n translation file failed because the old_string pattern did not match the actual file content. The operation attempted to insert a projectSwitcher translation block after the installDeviceConfirm/connectExistingInstead section, but the surrounding context (particularly the trailing }, before status:) did not align with what was in the file.

## Facts
- Tool: patch on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Operation failed: old_string did not match file content
- Target section ends at line 3187 with }, followed by status: { at line 3188
- New content attempted to insert projectSwitcher block with title, allProjects, newProject keys
- Suggested correct context shows installDeviceDesc, installDeviceConfirm, connectExistingInstead around lines 3183-3187

## Concepts
- i18n translation file
- patch string replacement
- English localization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 4 · Confidence: 1_
