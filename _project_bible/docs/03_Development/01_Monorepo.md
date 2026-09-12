---
title: Monorepo
document: 03-01
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Monorepo

## Recommended Structure

```text
lumina/
  apps/
    web/
    mobile/
  backend/
    functions/
    shared/
    ai/
  packages/
    domain/
    prompts/
    schemas/
    shared-types/
  docs/
  decisions/
  scripts/
  .github/
```

## Purpose

A monorepo keeps clients, backend, shared schemas, prompts, and documentation aligned.
