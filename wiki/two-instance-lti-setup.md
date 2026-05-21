# Two-Instance LTI 1.3 Setup Guide

**Summary**: Step-by-step guide for linking two separate Open edX instances via LTI 1.3 — one as Content Library provider, one as consumer.

**Sources**: `SMS-LTI 1.3 Setup Guide - Open edX library unit as LTI provider.pdf`

**Status**: DRAFT — being refined through live testing

**Last updated**: 2026-05-21

---

## Instances

| Role | LMS | Studio/CMS |
|------|-----|-----------|
| **Provider** (Tool) | `lms.provider.example.com` | `studio.provider.example.com` |
| **Consumer** (Platform) | `lms.consumer.example.com` | `studio.consumer.example.com` |

```
lms.consumer.example.com  (Consumer LMS)
  └─ LTI Consumer XBlock
       └─→  studio.provider.example.com  (Provider CMS)
                  └─ Content Library component
```

---

## Setup Steps

| # | Provider — `lms.provider.example.com` | Consumer — `lms.consumer.example.com` |
|---|----------------------------------------|-----------------------------------------------|
| **1** | **Enable feature flags** in `cms.yml`:<br>`FEATURES:`<br>`  ENABLE_CONTENT_LIBRARIES: true`<br>`  ENABLE_CONTENT_LIBRARIES_LTI_TOOL: true`<br><br>**Add CORS** in `cms.yml`:<br>`CORS_ORIGIN_WHITELIST:`<br>`  - https://lms.consumer.example.com`<br>`  - https://studio.consumer.example.com`<br>`  - https://app.consumer.example.com`<br><br>⚠️ All three Consumer domains required (LMS, Studio, app/MFE).<br><br>Restart CMS. | — |
| **2** | — | **Enable LTI XBlock** in `studio.consumer.example.com`:<br>Course → Settings → Advanced Settings → Advanced Module List → add `"lti_consumer"` → Save. |
| **3** | **Generate RSA key pair:**<br>`ssh-keygen -t rsa -f lti-tool.key -N ""`<br>`ssh-keygen -y -f lti-tool.key -e -m pem > lti-tool.pub`<br><br>Keep both files. | — |
| **4** | **Create Content Library** at<br>`https://app.provider.example.com/authoring/home`<br><br>→ New Library → set Org + Library ID<br>→ Add components<br>→ **Publish** all components<br><br>**Get Usage Key** per component:<br>Component → Details → Advanced details → copy Usage Key<br><br>**Launch URL** format:<br>`https://studio.provider.example.com`<br>`/api/libraries/v2/lti/1.3/launch/?id={USAGE_KEY}` | — |
| **→** | **Share with Consumer:**<br>• content of `lti-tool.pub`<br>• Login URL: `https://studio.provider.example.com/api/libraries/v2/lti/1.3/login/`<br>• Launch URL(s) from Step 4 | — |
| **5** | — | **Configure LTI Consumer XBlock** in `studio.consumer.example.com`:<br><br>Course unit → Add → Advanced → LTI Consumer → Edit<br><br>Set these fields (leave rest as default):<br>**LTI Version:** LTI 1.3<br>**Tool Launch URL:** Launch URL from Provider<br>**Tool Initiate Login URL:** Login URL from Provider<br>**Tool Public Key:** paste `lti-tool.pub` content<br>**Deep Linking Launch URL:** same as Tool Launch URL<br><br>Save. |
| **←** | — | **Share with Provider** (shown in block preview after save):<br>• Client ID<br>• Deployment ID (usually `1`)<br>• Keyset URL: `.../api/lti_consumer/v1/public_keysets/...`<br>• Access Token URL: `.../api/lti_consumer/v1/token/...`<br>• OIDC Callback URL: `.../api/lti_consumer/v1/launch/` |
| **6** | **Add LTI Tool Key** at<br>`https://lms.provider.example.com/admin/lti1p3_tool_config/ltitoolkey/`<br><br>*(LMS and CMS admin share the same tables)*<br><br>**Name:** e.g. `university-key`<br>**Private Key:** content of `lti-tool.key`<br>**Public Key:** content of `lti-tool.pub`<br><br>Save. | — |
| **7** | **Add LTI Tool Configuration** at<br>`/admin/lti1p3_tool_config/ltitool/`<br><br>**Title:** e.g. `University Consumer`<br>**Issuer:** `https://lms.consumer.example.com`<br>**Client id:** Client ID from Consumer<br>**Auth login url:** OIDC Callback URL from Consumer<br>**Auth token url:** Access Token URL from Consumer<br>**Key set url:** Keyset URL from Consumer<br>**Deployment ids:** `["1"]`<br>**Tool key:** key from Step 6<br><br>Save.<br><br>⚠️ **Issuer must be exact** — PyLTI1p3 looks up configs by `(iss, client_id)` pair. Wrong domain (e.g. missing `test-` prefix) causes: `iss ... not found in settings`. | — |
| **8** | **Link tool config to library** at<br>`/admin/content_libraries/contentlibrary/`<br><br>Find library → Edit → **Authorized lti tool configs** → select config from Step 7 → Save.<br><br>⚠️ Without this, all launches fail. | — |
| **9** | — | **Test**: go to course unit → **View Live** or **Preview**<br><br>Library component should load in iframe ✓ |

---

## Common Issues

| Error | Cause | Fix |
|-------|-------|-----|
| `iss ... not found in settings` | Issuer field wrong or missing in tool config | In Step 7, set **Issuer** to exact Consumer LMS URL: `https://lms.consumer.example.com`. Must match character-for-character (no trailing slash, correct subdomain). |
| `(blocked:origin)` / `(blocked:other)` / `"refused to connect"` | CORS missing on Provider CMS | In Provider `cms.yml`: add all three Consumer domains to `CORS_ORIGIN_WHITELIST` — `lms.consumer.*`, `studio.consumer.*`, `app.consumer.*` — then restart CMS. See Step 1. |
| `"Invalid LTI tool launch"` | Wrong Client ID or library not linked | Check Provider CMS logs; verify Client ID in Step 7; check "Authorized lti tool configs" in Step 8 |
| `"frame-ancestors CSP violation"` | CSP blocks iframe | Configure `frame-ancestors` to allow `lms.consumer.example.com` on Provider |
| JWT signature error | Wrong key or bad PEM format | Verify `lti-tool.pub` exported with `-m pem`; re-paste into XBlock |
| `lti_message_hint missing` | Wrong Login URL | Verify Tool Initiate Login URL points to `studio.provider.*`, not `lms.provider.*` |

---

## Related pages

- [[openedx-self-referential-setup]]
- [[openedx-content-libraries-lti-provider]]
- [[lti-consumer-xblock]]
- [[lti-launch-flow]]
