# LTI Reusable Configuration

**Summary**: `openedx-ltistore` plugin enables sharing one LTI config across multiple XBlocks via openedx-filters, eliminating per-block tool deployments.

**Sources**: `xblock-lti-consumer-readme.rst`, `openedx-ltistore-readme.md`

**Last updated**: 2026-05-21

---

## Problem solved

Default `lti_consumer` XBlock: each block instance has its own config (client ID, keys, URLs). Embed 50 blocks pointing to the same tool → 50 separate deployments on the tool side.

Reusable config: one record in ltistore admin → one Filter Key → paste into any number of XBlocks. Tool sees one deployment.

## Plugin

**`openedx-ltistore`** — separate pip package, maintained by open-craft.

- Repo: https://github.com/open-craft/openedx-ltistore
- Local source: `~/src/openedx-ltistore`
- Works with both LTI 1.1 and LTI 1.3
- Shares all values including access token URL and keyset URL for LTI 1.3

## How it works

`lti_consumer` XBlock calls the openedx-filters filter `org.openedx.xblock.lti_consumer.configuration.listed.v1` whenever it needs to fetch external configs. ltistore registers `lti_store.pipelines.GetLtiConfigurations` in that pipeline. When a block has an "External ID" set, ltistore returns the matching config record.

```
XBlock needs config
  → fires openedx-filters event
  → ltistore pipeline intercepts
  → looks up config by Filter Key
  → returns shared LTI config
```

## Full setup (devstack)

### 1. Install in both containers

```sh
# Studio container
make studio-shell
pip install -e /edx/src/openedx-ltistore
python manage.py cms migrate lti_store
exit

# LMS container
make lms-shell
pip install -e /edx/src/openedx-ltistore
exit
```

Note: migration runs on CMS (Studio) only — `migrate lti_store`.

### 2. Wire openedx-filters

Add to both LMS and Studio env configs (`lms/envs/devstack.py` or `private.py`, and `cms/envs/devstack.py`):

```python
OPEN_EDX_FILTERS_CONFIG = {
    "org.openedx.xblock.lti_consumer.configuration.listed.v1": {
        "fail_silently": False,
        "pipeline": [
            "lti_store.pipelines.GetLtiConfigurations"
        ]
    }
}
```

If `OPEN_EDX_FILTERS_CONFIG` already exists in the file, merge this key into it.

### 3. Restart both services

```sh
make lms-restart
make studio-restart
```

### 4. Enable per-course (waffle flag)

In LMS admin → WAFFLE_UTILS → Waffle flag course override:

| Field | Value |
|-------|-------|
| Waffle flag | `lti_consumer.enable_external_config_filter` |
| Course id | `<your course id>` |
| Override choice | Force On |
| Enabled | True |

URL: `http://localhost:18000/admin/waffle_utils/waffleflagcourseoverridemodel/`

### 5. Create LTI config in admin

1. Go to `http://localhost:18000/admin`
2. Find `LTI_STORE` section → **External lti configurations** → `+ Add`
3. Fill in tool details (client ID, keys, URLs, etc.)
4. Save — note the **Filter Key** value (format: `lti_store:1`)

### 6. Link config to XBlock

1. Edit the LTI consumer XBlock in Studio
2. Find the **External ID** field
3. Paste the Filter Key (e.g., `lti_store:1`)
4. Save

All XBlocks with the same External ID share that config record.

## Waffle flags

| Flag | Effect |
|------|--------|
| `lti_consumer.enable_external_config_filter` | Enables external config lookup for the course (per-course waffle) |
| `lti_consumer.enable_external_multiple_launch_urls` | Allows `lti_1p3_launch_url` override per individual block even when using shared config |

`enable_external_multiple_launch_urls` useful when one tool config serves multiple resources at different launch URLs (e.g., different content library blocks).

## Filter Key format

`lti_store:<id>` where `<id>` is the integer primary key of the config record in the ltistore DB. Example: `lti_store:1`.

This is what goes in the XBlock's **External ID** field — not a UUID, not just a number.

## Related pages

- [[lti-consumer-xblock]]
- [[lti-advantage-services]]
- [[lti-launch-flow]]
- [[deployment-id]]
