---
title: AI Architecture
document: 02-05
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# AI Architecture

## Principle

All AI runs server-side.

## AI Provider Abstraction

Lumina should not couple business logic directly to one AI provider. Backend functions should use an abstraction that allows routing to Vertex AI, OpenAI, or future providers.

## AI Processing Pipeline

```text
Content Source
  -> Extraction
  -> Understanding
  -> Knowledge Graph Update
  -> Knowledge Asset Generation
  -> Assessment Generation
```

## AI Recipes

AI Recipes are reusable prompts or workflows for generating outputs such as:

- Structured Notes
- Knowledge Cards
- Review Guides
- Assessments
- Discussion Questions
- Facilitator Guides
- Diagrams
