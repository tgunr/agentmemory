---
type: file_edit
title: Added provider_usage to Hermes status bar config via SSH
description: Modified /home/davec/.hermes/config.yaml on pve.local
resource: agentmemory://observation/obs_mu9qfjra_659b590abdda
tags: ["YAML configuration editing", "status bar fields", "remote SSH configuration management", "file_edit"]
timestamp: 2026-09-20T11:27:51.234050+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

A remote Python snippet over SSH modified the Hermes configuration YAML on pve.local. It added "provider_usage" to the status_bar.fields section under display, inserting it since it was not already present. The operation succeeded, changing the fields list from empty to containing only "provider_usage".

## Facts
- SSH connected to pve.local with BatchMode and 5s ConnectTimeout
- Remote Python script updated YAML at /home/davec/.hermes/config.yaml
- Inserted "provider_usage" into display.status_bar.fields list
- Fields list was empty before edit; result is ['provider_usage']
- Command exited with code 0, no errors

## Concepts
- YAML configuration editing
- status bar fields
- remote SSH configuration management

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
