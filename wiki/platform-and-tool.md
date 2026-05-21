# Platform and Tool

**Summary**: Defines the two principal parties in LTI 1.3 — Platform (host) and Tool (external app) — and their relationships.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## Definitions

**Platform** — traditionally an LMS, but any system that delegates functionality to external tools. Acts as an OpenID Provider for authentication. Sends LTI messages to tools.

**Tool** — external application or service providing functionality to the platform. Receives and validates LTI messages.

## Terminology shift from LTI 1.1

LTI 1.1 used "Tool Consumer" (= Platform) and "Tool Provider" (= Tool). LTI 1.3 dropped these terms to align with OAuth2 and OpenID Connect community conventions. Older docs and code may still use the old terms.

| Old term | LTI 1.3 term |
|----------|-------------|
| Tool Consumer | Platform |
| Tool Provider | Tool |

In Open edX: LMS = Platform (consumer), Content Libraries via CMS = Tool (provider). See [[lti-launch-flow]] for how they interact.

## Domain model

```
Platform
  └─ Deployment (one per tool integration, has deployment_id)
       └─ LTI Link (reference stored by platform)
            └─ Resource Link (LTI Link bound to a specific resource, has resource_link_id)
```

See [[deployment-id]] and [[resource-link]] for details.

## Multi-tenancy

A single platform (`iss`) may host multiple instances. Each message originates from one instance identified by `tool_platform.guid`. A tool may have multiple deployments on the same platform, all sharing the same `client_id` but different `deployment_id` values.

## Related pages

- [[lti-launch-flow]]
- [[deployment-id]]
- [[resource-link]]
- [[context]]
- [[roles]]
