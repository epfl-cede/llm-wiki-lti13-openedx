# SMS-LTI 1.3 Setup Guide — Source Summary

**Summary**: Real-world, tested guide for configuring Open edX Content Library content served via LTI 1.3 from Studio to LMS on the same instance.

**Sources**: `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Last updated**: 2026-05-21

---

## Document metadata

- **Tested on**: Teak release
- **Scope**: Same Open edX instance, Studio as provider, LMS as consumer
- **Type**: Operational step-by-step guide with working configuration

## What this doc covers

1. Prerequisites: feature flags and CORS in `cms.yml`
2. RSA key pair generation (PEM format)
3. Content Library creation and Usage Key extraction
4. LTI Consumer XBlock configuration in LMS
5. Studio Django Admin configuration (PyLTI 1.3 Tool Config)
6. Linking tool config to library via "Authorized lti tool configs"
7. Common errors and fixes

## Architecture summary

```
LMS Course → LTI Consumer XBlock → Studio LTI Provider → Library Content
(Platform/Consumer)                  (Tool/Provider)
```

Content Libraries v2 live in Studio API — not LMS. LTI provider endpoints are at `/api/libraries/v2/lti/`.

## Concept pages derived from this source

- [[openedx-self-referential-setup]] — complete step-by-step operational guide
- [[openedx-content-libraries-lti-provider]] — Studio as LTI provider: flags, URLs, Django Admin

## Related pages

- [[lti-consumer-xblock]]
- [[lti-launch-flow]]
- [[platform-and-tool]]
