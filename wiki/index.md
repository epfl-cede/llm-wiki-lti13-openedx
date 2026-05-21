# LTI 1.3 / Open edX Wiki — Index

This wiki covers LTI 1.3 implementation in Open edX, maintained by Claude Code.

---

## Source summaries

- [lti-core-spec-v1.3](lti-core-spec-v1.3.md) — IMS LTI Core Specification v1.3 (Apr 2019, Doc v3): protocol overview, claims, roles, services
- [xblock-lti-consumer-readme](xblock-lti-consumer-readme.md) — xblock-lti-consumer README: XBlock setup, LTI 1.3 config, LTI Advantage, reusable config
- [openedx-ltistore-readme](openedx-ltistore-readme.md) — openedx-ltistore README: filter mechanism, admin setup, Filter Key format
- [sms-lti-setup-guide](sms-lti-setup-guide.md) — Real-world setup guide (Teak): Studio as LTI provider, LMS as consumer, tested configuration

## Core concepts — protocol

- [platform-and-tool](platform-and-tool.md) — Two principal parties; terminology shift from LTI 1.1; domain model hierarchy
- [lti-launch-flow](lti-launch-flow.md) — OIDC 3-step launch: login init → auth redirect → JWT form POST; lti_message_hint; LMS URLs
- [jwt-claims](jwt-claims.md) — Required and optional claims for LtiResourceLinkRequest; full claim reference
- [deployment-id](deployment-id.md) — Immutable platform-tool integration identifier; account identifier pattern; OAuth token use
- [resource-link](resource-link.md) — LTI Link vs Resource Link; resource_link_id rules; copy-import behavior
- [context](context.md) — Course/group/section abstraction; context_id; type vocabulary
- [roles](roles.md) — System, institution, context roles; sub-roles; TestUser; anonymous launch
- [services](services.md) — Direct REST services; OAuth 2.0 bearer token flow; AGS, NRPS, Deep Linking
- [custom-parameters](custom-parameters.md) — Variable substitution syntax; all standard variables; vendor extensions

## Open edX implementation

- [lti-consumer-xblock](lti-consumer-xblock.md) — lti_consumer XBlock: Studio config, URL patterns, LTI_BASE vs LTI_API_BASE, key files
- [lti-advantage-services](lti-advantage-services.md) — AGS (grades), Deep Linking, NRPS: Open edX config and modes
- [lti-reusable-config](lti-reusable-config.md) — openedx-ltistore plugin; shared config across XBlocks; waffle flags
- [openedx-content-libraries-lti-provider](openedx-content-libraries-lti-provider.md) — Studio as LTI Tool provider: flags, URL patterns, PyLTI1p3 Django Admin, access gate
- [openedx-self-referential-setup](openedx-self-referential-setup.md) — Complete step-by-step for same-instance setup (Teak tested)

## Operations log

- [log](log.md)
