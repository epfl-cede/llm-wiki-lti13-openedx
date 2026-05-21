# LTI Core Specification v1.3 — Source Summary

**Summary**: Summary of the IMS Global LTI Core Specification v1.3 (Final Release, Document Version 3, April 2019).

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## Document metadata

- **Source URL**: https://www.imsglobal.org/spec/lti/v1p3/
- **Published**: 16 April 2019
- **Document version**: 3 (last updated 7 Feb 2023)
- **Status**: IMS Final Release, public adoption

## What this spec covers

The LTI 1.3 Core Specification defines:

1. Terminology: Platform, Tool, Deployment, Context, Resource Link, User, Role
2. The OIDC-based 3-step launch flow (LTI resource link launch request)
3. JWT structure for `LtiResourceLinkRequest` messages — required and optional claims
4. Role vocabularies (system, institution, context) and sub-roles
5. Custom parameter substitution variables
6. Service access via OAuth 2.0 bearer tokens
7. LTI links in IMS Common Cartridge format
8. LIS (Learning Information Services) integration

What it does NOT cover (defined in companion specs):
- Assignment and Grade Services (AGS) — `[LTI-AGS-20]`
- Deep Linking — `[LTI-DL-20]`
- Names and Role Provisioning Services (NRPS)
- IMS Security Framework (authentication details) — `[SEC-10]`

## Key changes from LTI 1.1

- Terminology: Tool Consumer/Provider → Platform/Tool
- Auth model: OAuth 1.0a HMAC-SHA1 → OIDC + RS256 JWT + OAuth 2.0
- Grade passback: LTI Outcomes 1.0 → AGS (Assignment and Grade Services)
- HTTPS now mandatory for all messages and service calls

## History

| Year | Version | Key change |
|------|---------|------------|
| 2006 | IMS Tools Interoperability | Origins |
| 2010 | Basic LTI / LTI 1.0 | First formal release |
| 2012 | LTI 1.1 | Added tool registration and grade return |
| 2019 | LTI 1.3 | OIDC security model, LTI Advantage services |

## Concept pages derived from this source

- [[platform-and-tool]] — Platform/Tool definitions, domain model
- [[lti-launch-flow]] — OIDC 3-step flow, lti_message_hint
- [[jwt-claims]] — Full claim reference for LtiResourceLinkRequest
- [[deployment-id]] — deployment_id rules and account identifier pattern
- [[resource-link]] — Resource Link concept and resource_link_id
- [[context]] — Context definition and type vocabulary
- [[roles]] — Full role vocabulary tables and sub-roles
- [[services]] — Service access and OAuth 2.0 token flow
- [[custom-parameters]] — Variable substitution reference

## Related pages

- [[lti-launch-flow]]
- [[jwt-claims]]
- [[platform-and-tool]]
