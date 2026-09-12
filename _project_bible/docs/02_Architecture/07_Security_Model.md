---
title: Security Model
document: 02-07
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Security Model

## Principles

- Auth required for private data.
- Least privilege by default.
- Server-side enforcement for sensitive operations.
- Group/community membership controls shared access.
- AI jobs verify ownership before processing.

## Client Security

Clients may request actions but cannot be trusted to enforce limits, billing, or authorization.

## Backend Security

Cloud Functions must verify identity, ownership, and plan limits before processing.
