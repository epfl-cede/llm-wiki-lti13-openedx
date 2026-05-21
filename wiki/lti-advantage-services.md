# LTI Advantage Services

**Summary**: The three LTI Advantage services supported by the `lti_consumer` XBlock — AGS (grades), Deep Linking, and NRPS (roster).

**Sources**: `xblock-lti-consumer-readme.rst`

**Last updated**: 2026-05-21

---

## Overview

LTI Advantage = LTI 1.3 + three optional service extensions. All are opt-in via Studio block settings. All use OAuth 2.0 bearer tokens for direct platform↔tool communication. See [[services]].

| Service | Abbrev | Purpose |
|---------|--------|---------|
| Assignment and Grade Services | AGS | Tool sends grades back to LMS |
| Deep Linking | LTI-DL | Tool returns content items to platform |
| Names and Role Provisioning Services | NRPS | Tool reads course roster |

## AGS — Assignment and Grade Services

### Enable

Studio block → **LTI Assignment and Grades Service** → choose mode.

### Two modes

**Declarative (default) — "Allow tools to submit grades only"**
- Platform creates one fixed LineItem for the block
- Tool can only send scores to that LineItem
- LMS owns grade structure

**Programmatic — "Allow tools to manage and submit grades"**
- Full AGS endpoint access
- Tool can create, update, delete multiple LineItems
- Tool can set multiple grades per student per problem
- Tool is responsible for grade management and linking back to LMS

Use declarative for simple single-score tools. Use programmatic for complex tools that need their own grade book structure.

### Service spec

Defined in `[LTI-AGS-20]` — separate spec document. See [[services]] for token flow.

## Deep Linking

### Enable

1. Studio block → **Deep linking** → set to `True`
2. Set **Deep Linking Launch URL** (get from tool; if not provided, try same URL as Tool Launch URL)

### What it does

Instead of directly launching to content, platform sends a content selection request to tool. Tool presents a picker UI. User selects content. Tool sends back content item descriptors to platform. Platform stores and displays selected content.

Used when tool hosts a library and the instructor needs to choose which specific item to embed.

### Service spec

Defined in `[LTI-DL-20]` — Deep Linking 2.0.

## NRPS — Names and Role Provisioning Services

### Enable

Studio block → **Enable LTI NRPS** → set to `True`.

### What it does

Tool can request the course membership list (names, emails, roles) directly from the LMS. Tool makes authenticated REST call to NRPS endpoint provided in the launch JWT. LMS returns roster data.

Used for tools that need to know who's in the course — grade books, attendance trackers, collaborative tools.

### Security note

NRPS exposes PII (names, emails). Only enable when tool needs it and is trusted.

## Related pages

- [[services]]
- [[lti-consumer-xblock]]
- [[lti-reusable-config]]
- [[jwt-claims]]
- [[roles]]
