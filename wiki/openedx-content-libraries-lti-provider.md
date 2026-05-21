# Open edX Content Libraries as LTI Provider

**Summary**: How Studio (CMS) acts as an LTI 1.3 Tool provider, serving Content Library components to external consumers.

**Sources**: `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Last updated**: 2026-05-21

---

## Why Studio, not LMS

Content Libraries v2 are authoring-side resources managed in Studio (CMS). The LTI provider endpoints live in Studio's API (`/api/libraries/v2/lti/`), not LMS. Learners view content through LMS, but the content is **served from Studio**.

```
LMS Course → LTI Consumer XBlock → Studio LTI Provider → Library Content
```

This is the opposite of what people expect. When configuring tools, all provider URLs point to Studio.

## Feature flags

Required in `cms.yml`:

```yaml
FEATURES:
  ENABLE_CONTENT_LIBRARIES: true
  ENABLE_CONTENT_LIBRARIES_LTI_TOOL: true
```

`ENABLE_CONTENT_LIBRARIES_LTI_TOOL` specifically enables the LTI provider endpoints.

## Provider URL patterns (Studio/CMS)

| Endpoint | URL |
|----------|-----|
| OIDC Login | `https://studio.example.com/api/libraries/v2/lti/1.3/login/` |
| Launch | `https://studio.example.com/api/libraries/v2/lti/1.3/launch/?id={usage_key}` |
| JWKS | `https://studio.example.com/api/libraries/v2/lti/1.3/pub/jwks/` |

The `?id=` parameter in the launch URL is the Usage Key of the specific library component. It is **required**.

### Usage Key format

```
lb:ORG:LIBRARY_SLUG:BLOCK_TYPE:BLOCK_ID
```

Example: `lb:CSM:test-lib:html:abc-123`

Get from: component Details Page → Advanced details.

## Source code

```
openedx/core/djangoapps/content_libraries/views.py   # LtiToolLoginView, LtiToolLaunchView, LtiToolJwksView
openedx/core/djangoapps/content_libraries/urls.py    # URL routing
```

## Django Admin configuration

Provider uses `PyLTI1p3` library. Two admin sections under **PyLTI 1.3 Tool Config**:

### LTI 1.3 tool keys

`Admin → PyLTI 1.3 Tool Config → LTI 1.3 tool keys`

Stores RSA key pairs used to sign and verify JWTs.

| Field | Value |
|-------|-------|
| Name | Descriptive label |
| Private Key | PEM private key (`lti-tool.key`) |
| Public Key | PEM public key (`lti-tool.pub`) |

Generate keys:
```bash
ssh-keygen -t rsa -f lti-tool.key -N ""
ssh-keygen -y -f lti-tool.key -e -m pem > lti-tool.pub
```

### LTI 1.3 tools

`Admin → PyLTI 1.3 Tool Config → LTI 1.3 tools`

One record per registered consumer (Platform). Registers the consumer's identity and endpoints.

| Field | Description |
|-------|-------------|
| Title | Label for this consumer |
| Issuer | Consumer LMS URL (e.g. `https://lms.example.com`) — must be exact |
| Client id | Client ID from consumer block |
| Auth login url | Consumer's OIDC callback URL |
| Auth token url | Consumer's OAuth 2.0 token URL |
| Key set url | Consumer's JWKS URL |
| Deployment ids | JSON array, e.g. `["1"]` |
| Tool key | RSA key pair from tool keys above |

## Access gate: Authorized lti tool configs

`Admin → Content Libraries → Content libraries → [library] → Authorized lti tool configs`

Each Content Library must explicitly authorize which tool configs (consumers) can launch its content. Without this, all launches fail.

This is a many-to-many relationship — one library can authorize multiple consumers; one consumer config can be authorized for multiple libraries.

## CORS requirement

Consumer (LMS) embeds Studio content in an iframe. Studio must allow cross-origin requests from LMS:

```yaml
# cms.yml
CORS_ORIGIN_WHITELIST:
  - https://lms.example.com
  - https://app.example.com   # MFE domain if different
```

Must include ALL domains that will iframe Studio content.

## Related pages

- [[openedx-self-referential-setup]]
- [[lti-launch-flow]]
- [[lti-consumer-xblock]]
- [[platform-and-tool]]
- [[jwt-claims]]
