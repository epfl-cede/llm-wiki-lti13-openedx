# LTI Reusable Configuration

**Summary**: `openedx-ltistore` plugin enables sharing one LTI config across multiple XBlocks, eliminating per-block tool deployments.

**Sources**: `xblock-lti-consumer-readme.rst`

**Last updated**: 2026-05-21

---

## Problem solved

Default `lti_consumer` XBlock: each block instance has its own config (client ID, keys, URLs). If you embed 50 blocks pointing to the same tool, you configure 50 separate deployments on the tool side.

Reusable config: one external config record → shared across any number of XBlocks via a single `external_config_id`. Tool sees one deployment.

## Plugin

**`openedx-ltistore`** — separate pip package, maintained by open-craft.

- Repo: https://github.com/open-craft/openedx-ltistore
- Local source: `~/src/openedx-ltistore`
- Works with both LTI 1.1 and LTI 1.3
- Shares all values including access token URL and keyset URL for LTI 1.3

## Setup

1. Install `openedx-ltistore` on LMS and Studio.

2. Enable per-course via waffle flag:
   - Go to LMS admin → WAFFLE_UTILS → Waffle flag course override
   - URL: `http://localhost:18000/admin/waffle_utils/waffleflagcourseoverridemodel/`
   - Create override:
     - **Waffle flag**: `lti_consumer.enable_external_config_filter`
     - **Course id**: `<your course id>`
     - **Override choice**: Force On
     - **Enabled**: True

3. Create an external LTI configuration in ltistore admin. See ltistore README for details.

4. In each XBlock, set **External Config ID** to the ltistore config ID.

## Waffle flags

| Flag | Effect |
|------|--------|
| `lti_consumer.enable_external_config_filter` | Enables external config lookup (per-course waffle) |
| `lti_consumer.enable_external_multiple_launch_urls` | Allows `lti_1p3_launch_url` override per individual block even when using shared config |

`enable_external_multiple_launch_urls` is useful when one tool config serves multiple resources at different launch URLs (e.g., different content library blocks).

## How it works

When `enable_external_config_filter` is on:

1. XBlock loads → looks up `external_config_id` instead of per-block config
2. ltistore plugin intercepts config resolution, returns shared config
3. Client ID, keys, token URL all come from shared record
4. OIDC flow proceeds normally — tool sees consistent client ID across blocks

## Related pages

- [[lti-consumer-xblock]]
- [[lti-advantage-services]]
- [[lti-launch-flow]]
- [[deployment-id]]
