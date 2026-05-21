# LTI Launch Flow

**Summary**: The three-step OIDC-based flow by which a Platform launches a user into a Tool.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`, `xblock-lti-consumer-readme.rst`, `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Last updated**: 2026-05-21

---

## Overview

LTI 1.3 uses OpenID Connect third-party initiated login. Three steps:

```
Platform (LMS)                    Tool
     |                              |
     |-- 1. OIDC login init ------->|  POST to tool's OIDC URL
     |   iss, login_hint,           |
     |   target_link_uri,           |
     |   lti_message_hint           |
     |                              |
     |<-- 2. Auth redirect ---------|  302 to platform's redirect_uri
     |   state=X, nonce=Y           |
     |                              |
     |-- 3. Launch (id_token) ----->|  POST id_token JWT to tool's launch URL
     |                              |
     |<-- Tool renders content -----|
```

In Open edX self-referential setup, LMS is Platform and CMS is Tool. See [[platform-and-tool]].

## Step 1 — OIDC Login Initiation

Platform POSTs to tool's OIDC URL with:

| Parameter | Description |
|-----------|-------------|
| `iss` | Platform identifier (issuer) |
| `login_hint` | Stable user identifier at the issuer |
| `target_link_uri` | Tool endpoint for the resource |
| `lti_message_hint` | Cache key for launch context data |
| `client_id` | Tool's client ID as registered |
| `deployment_id` | Identifies this tool deployment |

`lti_message_hint` is critical — see [[lti-launch-flow#lti_message_hint]].

## Step 2 — Auth Redirect

Tool validates the login request, generates `state` (CSRF) and `nonce` (replay protection), redirects user back to platform's `redirect_uri` with those params.

## Step 3 — Launch

Platform builds the LTI message as a JSON object, encodes it as a signed JWT (`id_token`), sends via form POST to tool's launch URL:

```http
POST https://tool.example.com/launch/
Content-Type: application/x-www-form-urlencoded

id_token=eyJhbGci...&state=X
```

Tool validates JWT signature against platform's JWKS, then renders content.

## lti_message_hint

Cache key, not a security token. Flow:

1. Platform prepares `Lti1p3LaunchData`, caches it, returns cache key as `lti_message_hint`
2. Tool receives `lti_message_hint` in step 1
3. Tool echoes it back in step 3 (or platform retrieves from state)
4. Platform uses key to fetch cached launch context

If cache expires between steps 1 and 3, launch fails with: `"The lti_message_hint is missing or empty."`

In Open edX xblock-lti-consumer: `utils.py:149` — `cache_lti_1p3_launch_data()`, `utils.py:284` — `get_lti_1p3_launch_data_cache_key()`.

## Message type

The core launch message type is `LtiResourceLinkRequest`. See [[jwt-claims]] for full claim structure.

## Security requirements

- All endpoints MUST use HTTPS
- All URLs in messages and services MUST be HTTPS
- Platform validates `state` to prevent CSRF
- Platform validates `nonce` to prevent replay
- Tool validates JWT signature against platform JWKS

## Open edX provider-side URLs

When Studio/CMS is the Tool (Content Libraries as LTI provider):

| Role in flow | URL |
|-------------|-----|
| OIDC Login initiation (step 1 target) | `https://studio.example.com/api/libraries/v2/lti/1.3/login/` |
| Launch endpoint (step 3 target) | `https://studio.example.com/api/libraries/v2/lti/1.3/launch/?id={usage_key}` |
| Provider JWKS | `https://studio.example.com/api/libraries/v2/lti/1.3/pub/jwks/` |

`?id=` param in launch URL = Usage Key of library component (`lb:ORG:SLUG:TYPE:ID`). Required.

See [[openedx-content-libraries-lti-provider]] for full provider architecture.

## Open edX consumer-side URLs

When LMS is the Platform (using `lti_consumer` XBlock):

| Role in flow | URL |
|-------------|-----|
| OIDC Callback (redirect_uri, step 2) | `/api/lti_consumer/v1/launch/` |
| Platform JWKS (tool fetches to verify) | `/api/lti_consumer/v1/public_keysets/<uuid>` |
| OAuth 2.0 token endpoint | `/api/lti_consumer/v1/token/<uuid>` |

`LTI_API_BASE` setting controls the host for JWKS and token URLs — must be internet-accessible so the tool server can reach them. `LTI_BASE` controls the OIDC callback URL.

See [[lti-consumer-xblock]] for full config details.

## Related pages

- [[platform-and-tool]]
- [[jwt-claims]]
- [[deployment-id]]
- [[services]]
- [[lti-consumer-xblock]]
