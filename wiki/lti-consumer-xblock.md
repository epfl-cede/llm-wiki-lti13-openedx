# LTI Consumer XBlock

**Summary**: The `lti_consumer` XBlock is how Open edX acts as an LTI Platform (consumer). It embeds external LTI tools in course content.

**Sources**: `xblock-lti-consumer-readme.rst`, `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Last updated**: 2026-05-21

---

## Role in LTI ecosystem

`lti_consumer` XBlock = Open edX LMS acting as **Platform** (consumer). It initiates LTI launches to external **Tools** (providers). See [[platform-and-tool]].

## Installation

Pre-installed on every Open edX instance. No extra installation required.

Enable per-course in Studio:
1. Course → Settings → Advanced Settings
2. `advanced_modules` → add `"lti_consumer"`
3. Save

## LTI versions supported

| Version | Auth mechanism | Grade passback |
|---------|---------------|----------------|
| LTI 1.1 | OAuth 1.0a HMAC-SHA1 | Basic Outcomes 1.1 |
| LTI 1.2 | OAuth 1.0a | Basic Outcomes 1.1 |
| LTI 1.3 | OIDC + JWT (RS256) | AGS |
| LTI 2.0 | — | Result Service 2.0 |

## LTI 1.3 — What the Platform exposes

After creating an LTI block, Studio preview shows these values to give to the external tool:

| Parameter | URL pattern |
|-----------|------------|
| Client ID | UUID generated per XBlock (or per external config) |
| Deployment ID | `"1"` (default) |
| Keyset URL | `http://<LTI_API_BASE>/api/lti_consumer/v1/public_keysets/<uuid>` |
| Access Token URL | `http://<LTI_API_BASE>/api/lti_consumer/v1/token/<uuid>` |
| OIDC Callback URL | `http://<LTI_BASE>/api/lti_consumer/v1/launch/` |

### LTI_BASE vs LTI_API_BASE

Critical distinction for dev environments:

- `LTI_BASE` — base URL for OIDC Callback URL (where browser is redirected back). Can be localhost in dev.
- `LTI_API_BASE` — base URL for Keyset and Token URLs. **Must be internet-accessible** (tool server fetches these directly). Use ngrok in dev.

```python
# lms/envs/private.py and cms/envs/private.py
LTI_BASE = "http://localhost:18000"
LTI_API_BASE = "http://<your_ngrok>.ngrok.io"
```

## LTI 1.3 — What the Platform needs from the tool

Configure in Studio block edit:

| Studio field | What it maps to |
|-------------|----------------|
| Tool Launch URL | Tool's launch endpoint (`target_link_uri`) |
| Tool Initiate Login URL | Tool's OIDC login initiation URL |
| Tool Public Key | PEM public key of the tool (alternative to Keyset URL) |
| Tool Keyset URL | Tool provider's JWKS URL (alternative to Tool Public Key) |

When provider is Open edX Studio, Tool Public Key = content of `lti-tool.pub` generated on the provider side.

## Collecting consumer config for the provider

After saving the XBlock, Studio preview displays values the provider (tool) needs:

| Value | Example |
|-------|---------|
| Client ID | `86f4767d-aa63-4f48-8a7a-250c7eadef91` |
| Deployment ID | `1` |
| Keyset URL | `https://lms.example.com/api/lti_consumer/v1/public_keysets/<uuid>` |
| Access Token URL | `https://lms.example.com/api/lti_consumer/v1/token/<uuid>` |
| OIDC Callback URL | `https://lms.example.com/api/lti_consumer/v1/launch/` |

Copy all of these to the provider's Django Admin configuration. See [[openedx-self-referential-setup]] for full workflow.

## LTI 1.3 Studio settings (XBlock fields)

From `lti_xblock.py`:

| Field | Description |
|-------|-------------|
| `lti_1p3_launch_url` | Tool's launch URL |
| `lti_1p3_oidc_url` | Tool's OIDC initiation URL |
| `lti_1p3_client_id` | Client ID issued by tool provider |
| `lti_1p3_redirect_uris` | Must include this LMS's launch endpoint |
| `lti_1p3_tool_keyset_url` | Tool provider's JWKS URL |

## Consumer-side URL patterns (LMS)

```
/api/lti_consumer/v1/keyset/<uuid>/           # Consumer's JWKS (public keys)
/api/lti_consumer/v1/launch/                   # OIDC callback / launch endpoint
/api/lti_consumer/v1/token/<uuid>/             # OAuth 2.0 access token endpoint
/api/lti_consumer/v1/public_keysets/<uuid>/    # Alternative keyset URL
```

See [[lti-launch-flow]] for how these URLs fit into the OIDC flow.

## Key source files

Local source: `~/src/xblock-lti-consumer`

```
lti_consumer/lti_xblock.py:315      # lti_1p3_launch_url field definition
lti_consumer/lti_xblock.py:1693     # get_lti_1p3_launch_data()
lti_consumer/plugin/views.py:183    # launch_gate_endpoint() — OIDC login handler
lti_consumer/plugin/views.py:199    # lti_message_hint check
lti_consumer/plugin/views.py:105    # public_keyset_endpoint()
lti_consumer/plugin/urls.py         # URL routing
lti_consumer/lti_1p3/consumer.py    # prepare_preflight_url(), generate_launch_request()
lti_consumer/utils.py:149           # cache_lti_1p3_launch_data()
lti_consumer/utils.py:284           # get_lti_1p3_launch_data_cache_key()
lti_consumer/data.py:45             # Lti1p3LaunchData dataclass
lti_consumer/models.py              # LtiConfiguration, Lti1p3Passport
```

## Testing against external tools

**LTI 1.1**: http://lti.tools/saltire/ — set LTI Passports to `"test:test:secret"`

**LTI 1.3**: https://lti-ri.imsglobal.org/lti/tools/ — IMS Global reference implementation. Requires ngrok or similar for `LTI_API_BASE`.

## Related pages

- [[platform-and-tool]]
- [[lti-launch-flow]]
- [[lti-advantage-services]]
- [[lti-reusable-config]]
- [[services]]
- [[deployment-id]]
