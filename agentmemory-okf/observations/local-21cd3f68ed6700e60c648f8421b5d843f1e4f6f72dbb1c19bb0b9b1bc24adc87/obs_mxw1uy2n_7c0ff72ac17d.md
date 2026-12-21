---
type: FileRead
title: Read pyproject.toml for opportunity-scanner project
description: Project configuration file at /home/davec/.hermes/kanban/workspaces/t_a432cdc0/pyproject.toml
resource: agentmemory://observation/obs_mxw1uy2n_7c0ff72ac17d
tags: ["pyproject.toml", "Python packaging", "setuptools", "project configuration", "fileread"]
timestamp: 2026-12-20T16:17:48.287517+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 2
confidence: 1
---
# Summary

Read the pyproject.toml configuration file for the opportunity-scanner project, which defines it as a configuration layer for a daily opportunity scanner targeting maker/CNC/laser/sign/cabinet shops. The file establishes package metadata, build settings, dependencies, and entry points for the opportunity_scanner Python package.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/pyproject.toml
- Project name: opportunity-scanner, version 0.1.0
- Description: Daily opportunity scanner for maker/CNC/laser/sign/cabinet shops: configuration layer
- Build system: setuptools>=68 with backend setuptools.build_meta
- Python requirement: >=3.10
- Dependencies: PyYAML>=6.0
- Console script: opportunity-scanner = opportunity_scanner.config:main
- Package: opportunity_scanner

## Concepts
- pyproject.toml
- Python packaging
- setuptools
- project configuration

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/pyproject.toml`

_Importance: 2 · Confidence: 1_
