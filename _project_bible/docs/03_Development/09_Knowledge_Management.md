---
title: Knowledge Management Strategy
document: 03-09
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Knowledge Management Strategy

## Purpose

This document defines where Lumina project knowledge belongs so the project remains stable, searchable, and easy to resume.

## Source of Truth Decision Tree

```mermaid
flowchart TD
  A[New Information] --> B{What type of information is it?}
  B -->|Product or architecture specification| C[Project Bible]
  B -->|Implementation code or config| D[GitHub Repository]
  B -->|Long-term rationale or major decision| E[OpenBrain]
  B -->|Temporary brainstorming| F[ChatGPT Conversation]

  C --> C1[Update Markdown docs]
  D --> D1[Commit to Git]
  E --> E1[Capture concise decision and rationale]
  F --> F1[Discard unless promoted]
```

## Project Bible

The Project Bible stores stable product and architecture documentation.

Use it for:

- product requirements
- architecture
- domain model
- data model
- AI workflows
- development standards
- design guidance

## GitHub

GitHub stores implementation and versioned documentation.

Use it for:

- code
- configuration
- tests
- Project Bible files
- changelog
- issues and pull requests

## OpenBrain

OpenBrain stores long-term memory and rationale.

Use it for:

- why Nuxt was chosen over Flutter Web
- why Lumina uses Workspaces and Learning Spaces
- why AI processing is server-side
- why Firebase and GCP are used
- major product pivots
- durable decisions that should be remembered months later

Do not use OpenBrain for:

- routine TODOs
- small bugs
- daily progress
- code snippets
- temporary notes

## ChatGPT

ChatGPT is the working space for active design, drafting, and development support. Important outputs should be promoted into the Project Bible, GitHub, or OpenBrain.

## Session Closeout Checklist

At the end of a meaningful Lumina session:

1. Update Project Bible files if documentation changed.
2. Update `CHANGELOG.md`.
3. Save major rationale to OpenBrain when appropriate.
4. Commit files to GitHub.
