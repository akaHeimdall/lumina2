---
title: Domain Model
document: 02-02
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Domain Model

## Core Objects

### Workspace

Top-level organizational container for learning activity.

### Learning Space

A structured learning area inside a Workspace.

### Content Source

An input added to Lumina, such as a PDF, document, link, image, recording, or video.

### Session

A time-based learning event such as a lecture, sermon, training, meeting, podcast, or workshop.

### Knowledge Node

A concept, theme, passage, term, person, skill, or topic discovered in content.

### Knowledge Asset

A generated or curated artifact such as notes, summaries, cards, diagrams, timelines, or guides.

### Assessment

A quiz, practice test, reflection, discussion prompt, or evaluation.

### Community

An invite-only group connected to learning.

### AI Recipe

A repeatable instruction pattern used by the AI processing layer.

## Relationship Diagram

```mermaid
erDiagram
  WORKSPACE ||--o{ LEARNING_SPACE : contains
  LEARNING_SPACE ||--o{ CONTENT_SOURCE : has
  LEARNING_SPACE ||--o{ SESSION : has
  CONTENT_SOURCE ||--o{ KNOWLEDGE_NODE : extracts
  SESSION ||--o{ KNOWLEDGE_NODE : extracts
  KNOWLEDGE_NODE ||--o{ KNOWLEDGE_ASSET : supports
  LEARNING_SPACE ||--o{ ASSESSMENT : includes
  LEARNING_SPACE ||--o{ COMMUNITY : hosts
```
