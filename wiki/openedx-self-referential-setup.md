# Open edX Self-Referential LTI 1.3 Setup

**Summary**: Step-by-step guide for configuring Open edX so Studio serves Content Library content as LTI 1.3 provider to LMS acting as consumer. Tested on Teak release.

**Sources**: `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Last updated**: 2026-05-21

---

## Overview

```
LMS Course → LTI Consumer XBlock → Studio LTI Provider → Library Content
(Platform/Consumer)                  (Tool/Provider)
```

- **Provider** = Studio/CMS: hosts Content Libraries, serves via LTI 1.3
- **Consumer** = LMS: embeds library content through LTI Consumer XBlock

See [[openedx-content-libraries-lti-provider]] for why Studio (not LMS) is the provider.

## Prerequisites

### Feature flags — `cms.yml`

```yaml
FEATURES:
  ENABLE_CONTENT_LIBRARIES: true
  ENABLE_CONTENT_LIBRARIES_LTI_TOOL: true
```

### CORS — `cms.yml`

```yaml
CORS_ORIGIN_WHITELIST:
  - https://your-lms-domain.com
  - https://your-app-domain.com   # if MFE on different domain
```

Add ALL LMS/MFE domains that will embed Studio content. Both LMS and Studio must use HTTPS.

---

## Step 1: Provider — Generate RSA Key Pair

```bash
ssh-keygen -t rsa -f lti-tool.key -N ""
ssh-keygen -y -f lti-tool.key -e -m pem > lti-tool.pub
```

- `lti-tool.key` — private key (paste into Django Admin in Step 4)
- `lti-tool.pub` — public key in PEM format (paste into XBlock in Step 3 and Django Admin in Step 4)

Keep both files. The `-m pem` flag is required for the public key export.

---

## Step 2: Provider — Create Content Library

1. Go to Library Authoring MFE: `https://app.example.com/authoring/libraries`
2. Click **+ New Library**
3. Configure:
   - **Library Name**: any name
   - **Organization**: your org code
   - **Library ID**: meaningful slug (e.g., `lti-test-library`)
4. Add content components (HTML, Problem, Drag-and-Drop, etc.)
5. **Publish** the components

### Get Component Launch URL

For each component: **Details Page → Advanced details** → copy Usage Key.

Usage Key format: `lb:ORG:LIBRARY_SLUG:BLOCK_TYPE:BLOCK_ID`

Launch URL format:
```
https://studio.example.com/api/libraries/v2/lti/1.3/launch/?id={USAGE_KEY}
```

Example:
```
https://studio.example.com/api/libraries/v2/lti/1.3/launch/?id=lb:CSM:test-lib:html:abc-123
```

The `?id=` parameter is **required**.

---

## Step 3: Consumer — Configure LTI Consumer XBlock

1. Open course in Studio
2. Settings → Advanced Settings → add `"lti_consumer"` to Advanced Module List
3. In course unit: Add Advanced → LTI Consumer
4. Edit block and configure:

| Field | Value |
|-------|-------|
| Display Name | Any descriptive name |
| LTI Version | LTI 1.3 |
| Tool Launch URL | Launch URL from Step 2 |
| Tool Initiate Login URL | `https://studio.example.com/api/libraries/v2/lti/1.3/login/` |
| Tool Public Key | Content of `lti-tool.pub` from Step 1 |

5. Save the block

### Collect Consumer Configuration

After saving, the block displays these values — copy all for Step 4:

| Value | Example |
|-------|---------|
| Client ID | `86f4767d-aa63-4f48-8a7a-250c7eadef91` |
| Deployment ID | `1` |
| Keyset URL | `https://lms.example.com/api/lti_consumer/v1/public_keysets/...` |
| Access Token URL | `https://lms.example.com/api/lti_consumer/v1/token/...` |
| OIDC Callback URL | `https://lms.example.com/api/lti_consumer/v1/launch/` |

---

## Step 4: Provider — Studio Django Admin Configuration

### 4.1: Add LTI Tool Key

**Admin → PyLTI 1.3 Tool Config → LTI 1.3 tool keys → Add**

| Field | Value |
|-------|-------|
| Name | Any descriptive name (e.g., "Self-LTI Key") |
| Private Key | Content of `lti-tool.key` from Step 1 |
| Public Key | Content of `lti-tool.pub` from Step 1 |

Save.

### 4.2: Add LTI Tool Configuration

**Admin → PyLTI 1.3 Tool Config → LTI 1.3 tools → Add**

| Field | Value |
|-------|-------|
| Title | Any descriptive name (e.g., "LMS Consumer") |
| Issuer | `https://lms.example.com` (Consumer LMS URL) |
| Client id | Client ID from Step 3 |
| Auth login url | OIDC Callback URL from Step 3 |
| Auth token url | Access Token URL from Step 3 |
| Key set url | Keyset URL from Step 3 |
| Deployment ids | JSON array: `["1"]` (or your Deployment ID) |
| Tool key | Select key created in 4.1 |

Save. Note the **ID** of this configuration.

### 4.3: Link Configuration to Library

**Admin → Content Libraries → Content libraries**

1. Find your library from Step 2
2. Click to edit
3. In **"Authorized lti tool configs"**: select the tool configuration from 4.2
4. Save

This is the access gate — without this, launches fail with "Invalid LTI tool launch".

---

## Step 5: Verify

1. Go to LMS course unit with the LTI Consumer block
2. Click **View Live** or **Preview**
3. Library component loads in iframe ✓

---

## Common Issues

| Error | Cause | Fix |
|-------|-------|-----|
| `"refused to connect"` | CORS misconfiguration or HTTP used | Add LMS domain to `CORS_ORIGIN_WHITELIST` in `cms.yml`; ensure both use HTTPS |
| `"Invalid LTI tool launch"` | Wrong Client ID or library not linked | Check Studio logs; verify Client ID matches; confirm library has tool config in "Authorized lti tool configs" |
| `"frame-ancestors CSP violation"` | Missing CSP header | Configure `frame-ancestors` policy to allow LMS domain |

---

## Configuration Summary

### Provider (Studio) URLs

| Endpoint | URL |
|----------|-----|
| Login | `https://studio.example.com/api/libraries/v2/lti/1.3/login/` |
| Launch | `https://studio.example.com/api/libraries/v2/lti/1.3/launch/?id={usage_key}` |
| JWKS | `https://studio.example.com/api/libraries/v2/lti/1.3/pub/jwks/` |

### Full `cms.yml` config block

```yaml
FEATURES:
  ENABLE_CONTENT_LIBRARIES: true
  ENABLE_CONTENT_LIBRARIES_LTI_TOOL: true

CORS_ORIGIN_WHITELIST:
  - https://lms.example.com
  - https://app.example.com
```

## Related pages

- [[openedx-content-libraries-lti-provider]]
- [[lti-consumer-xblock]]
- [[lti-launch-flow]]
- [[deployment-id]]
- [[platform-and-tool]]
