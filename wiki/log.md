# Operations Log

Append-only record of all wiki operations.

---

## 2026-05-21 — Two-instance setup guide: live testing complete

**Pages updated**:
- `two-instance-lti-setup.md` — status changed from DRAFT to Tested (Teak); fixes from live testing: Issuer field required in PyLTI1p3 tool config; CORS_ORIGIN_WHITELIST needs all three consumer domains (LMS, Studio, app/MFE); real hostnames replaced with example.com

---

## 2026-05-21 — Ingest: SMS-LTI 1.3 Setup Guide PDF

**Source**: `raw/SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Tested on**: Teak release

**Pages created**:
- `sms-lti-setup-guide.md` — source summary
- `openedx-self-referential-setup.md` — complete step-by-step operational guide (same-instance setup)
- `openedx-content-libraries-lti-provider.md` — Studio as LTI provider: feature flags, URLs, PyLTI1p3 Django Admin, CORS, access gate

**Pages updated**:
- `lti-consumer-xblock.md` — added Tool Public Key field; added "Collecting consumer config" section with all values to copy to provider; added source
- `lti-launch-flow.md` — added provider-side URL table (Studio/CMS); added source
- `index.md` — added 3 new pages

---

## 2026-05-21 — Ingest: openedx-ltistore README

**Source**: `raw/openedx-ltistore-readme.md`

**Pages created**:
- `openedx-ltistore-readme.md` — source summary

**Pages updated**:
- `lti-reusable-config.md` — full rewrite: added openedx-filters mechanism, correct field name ("External ID" not "External Config ID"), Filter Key format (`lti_store:<id>`), migration command, full step-by-step setup, added source
- `index.md` — added openedx-ltistore-readme entry

---

## 2026-05-21 — Ingest: xblock-lti-consumer README

**Source**: `raw/xblock-lti-consumer-readme.rst`

**Pages created**:
- `xblock-lti-consumer-readme.md` — source summary
- `lti-consumer-xblock.md` — XBlock architecture, Studio settings, URL patterns, LTI_BASE vs LTI_API_BASE
- `lti-advantage-services.md` — AGS (declarative vs programmatic), Deep Linking, NRPS
- `lti-reusable-config.md` — openedx-ltistore plugin, waffle flags

**Pages updated**:
- `lti-launch-flow.md` — added Open edX consumer-side URL section; added source
- `services.md` — added Open edX token endpoint URL; added LTI Advantage link; added source
- `index.md` — added new pages, reorganized into protocol + Open edX sections

---

## 2026-05-21 — Initial ingest: LTI Core Spec v1.3

**Source**: `raw/Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Pages created**:
- `lti-core-spec-v1.3.md` — source summary
- `platform-and-tool.md` — Platform/Tool definitions, LTI 1.1 terminology mapping, domain model
- `lti-launch-flow.md` — OIDC 3-step flow, lti_message_hint mechanism
- `jwt-claims.md` — full claim reference for LtiResourceLinkRequest
- `deployment-id.md` — deployment_id rules, account identifier pattern, OAuth token use
- `resource-link.md` — LTI Link vs Resource Link, resource_link_id semantics
- `context.md` — context definition, type vocabulary (LIS v2.0 derived)
- `roles.md` — all three role levels, sub-roles, TestUser, anonymous launch rules
- `services.md` — OAuth 2.0 token flow for services, AGS/NRPS/Deep Linking pointers
- `custom-parameters.md` — variable substitution syntax, all standard variables
- `index.md` — table of contents
- `log.md` — this file
