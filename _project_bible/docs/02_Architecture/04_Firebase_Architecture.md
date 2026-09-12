---
title: Firebase Architecture
document: 02-04
version: 0.4
status: Draft
last_updated: 2026-07-03
owner: Saeed Richardson
product: Lumina
tagline: Illuminate Your Learning
---

# Firebase Architecture

## Services

- Firebase Authentication for identity.
- Cloud Firestore for application data.
- Firebase Storage for uploaded Content Sources and media.
- Cloud Functions for backend logic and AI orchestration.
- Firebase Cloud Messaging for notifications in later versions.

## Environment Strategy

- Development Firebase project.
- Production Firebase project.
- Separate environment variables and service accounts.

## Data Access

Client apps read and write user-facing data through Firestore rules. Sensitive operations and AI processing run through Cloud Functions.
