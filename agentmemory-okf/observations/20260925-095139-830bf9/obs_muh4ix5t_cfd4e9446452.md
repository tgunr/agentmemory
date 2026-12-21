---
type: Error
title: Skill create failed: write_file needs file_content
description: skill_manage attempted to create or write the macos-quicklook skill but supplied content where write_file required file_content
resource: agentmemory://observation/obs_muh4ix5t_cfd4e9446452
tags: ["macOS Quick Look", "Quick Look extensions .appex and .qlgenerator", "Uniform Type Identifier UTI", "LaunchServices handlerpref and claimed UTIs", "qlmanage and mdls", "codesign and app extension validation", "skill management API parameter schema", "file_content vs content parameter", "error"]
timestamp: 2026-09-25T15:36:46.430679+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A skill_manage call attempted to create or write a macOS Quick Look diagnostics skill but failed because the write_file operation used content instead of file_content. The supplied content contains detailed diagnostic and remediation guidance, but it was not applied. The fix is to resend the skill text under file_content for write_file or use the correct create operation.

## Facts
- The skill_manage call tried to create a skill named macos-quicklook for diagnosing or repairing macOS Quick Look preview and thumbnail failures, including Quick Look app extensions .appex and generators .qlgenerator.
- Intended skill guidance includes checking that files are non-empty before trusting mdls output, using qlmanage -m plugins as authoritative registration state, and distinguishing missing registration, UTI mismatch, and internal plugin errors.
- The documented procedure covers mdls metadata, finding app extensions with find and inspecting Info.plist QLSupportedContentTypes with plutil, checking LaunchServices handlerpref and claimed UTIs with lsregister, validating codesign, forcing a generator with qlmanage -c and -g, and inspecting com.apple.quicklook logs with log show.
- Remediation guidance covers re-registering with lsregister -f and flushing caches with qlmanage -r and qlmanage -r cache, reassociating UTIs or files, reporting internal importer failures to vendors, and confirming changes with the user before altering conflicting system associations.
- The tool returned an error: operations[1] write_file on macos-quicklook required file_content; the carried content key is for create or a full-rewrite patch, so the text needed to be moved to file_content.
- The skill creation failed and no successful skill write was reported.

## Concepts
- macOS Quick Look
- Quick Look extensions .appex and .qlgenerator
- Uniform Type Identifier UTI
- LaunchServices handlerpref and claimed UTIs
- qlmanage and mdls
- codesign and app extension validation
- skill management API parameter schema
- file_content vs content parameter

_Importance: 3 · Confidence: 1_
