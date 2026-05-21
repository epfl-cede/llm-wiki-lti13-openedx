# JWT Claims

**Summary**: All claims in the LTI 1.3 `id_token` JWT for a `LtiResourceLinkRequest` launch — required and optional.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## JWT structure

Platform encodes the LTI message as a JSON object → JWT. Each top-level property becomes a claim. Sent as `id_token` in form POST. Receivers MUST ignore unknown claims.

## Required claims

| Claim | Value |
|-------|-------|
| `https://purl.imsglobal.org/spec/lti/claim/message_type` | `"LtiResourceLinkRequest"` |
| `https://purl.imsglobal.org/spec/lti/claim/version` | `"1.3.0"` |
| `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Stable string, max 255 ASCII chars. See [[deployment-id]]. |
| `https://purl.imsglobal.org/spec/lti/claim/target_link_uri` | MUST match `target_link_uri` from OIDC login. Tool uses this for final redirect (login request is unsigned). |
| `https://purl.imsglobal.org/spec/lti/claim/resource_link` | Object with required `id`. See [[resource-link]]. |
| `sub` | Stable user identifier unique to `iss`. Max 255 ASCII. Omitted for anonymous launch. |
| `https://purl.imsglobal.org/spec/lti/claim/roles` | Array of role URIs. Can be empty. See [[roles]]. |

Standard OIDC claims (`iss`, `aud`, `exp`, `iat`, `nonce`, `azp`) also required per IMS Security Framework.

## resource_link claim

```json
"https://purl.imsglobal.org/spec/lti/claim/resource_link": {
  "id": "200d101f-2c14-434a-a0f3-57c2a42369fd",
  "description": "optional",
  "title": "optional"
}
```

`id` — REQUIRED, platform-wide unique, stable, max 255 ASCII. Must change on copy/export-import.

## User identity claims (OIDC standard)

`given_name`, `family_name`, `name`, `email`, `locale` — all optional. Platform may add any OIDC Standard Claims.

### Anonymous launch

Omit `sub` and all user identity claims. `roles` claim still required (may be empty array).

## Optional claims

### context claim

```json
"https://purl.imsglobal.org/spec/lti/claim/context": {
  "id": "c1d887f0-...",
  "label": "CPS 435",
  "title": "CPS 435 Learning Analytics",
  "type": ["http://purl.imsglobal.org/vocab/lis/v2/course#CourseOffering"]
}
```

`id` — unique within `deployment_id`, max 255 ASCII. See [[context]].

### tool_platform claim

```json
"https://purl.imsglobal.org/spec/lti/claim/tool_platform": {
  "guid": "ex/48bbb541-...",
  "product_family_code": "...",
  "name": "LMS from Example University"
}
```

`guid` — REQUIRED if claim present, stable, max 255 ASCII, UUID recommended.

### role_scope_mentor claim

Array of user IDs the launching user can access as mentor. MUST only appear when `Mentor` role is in `roles` claim.

```json
"https://purl.imsglobal.org/spec/lti/claim/role_scope_mentor": [
  "fad5fb29-...",
  "5d7373de-..."
]
```

### launch_presentation claim

```json
"https://purl.imsglobal.org/spec/lti/claim/launch_presentation": {
  "document_target": "iframe",
  "height": 320,
  "width": 240,
  "return_url": "https://platform.example.edu/..."
}
```

`document_target` values: `frame`, `iframe`, `window`.

`return_url` — if provided, platform MUST support these query params on redirect back: `lti_errormsg`, `lti_msg` (user-facing), `lti_errorlog`, `lti_log` (log-facing).

### lis claim

```json
"https://purl.imsglobal.org/spec/lti/claim/lis": {
  "person_sourcedid": "example.edu:71ee...",
  "course_offering_sourcedid": "example.edu:SI182-F16",
  "course_section_sourcedid": "example.edu:SI182-001-F16"
}
```

### custom claim

Key-value map. Values always strings. Empty string valid, `null` not valid. Supports variable substitution. See [[custom-parameters]].

### Vendor extension claims

Must use fully-qualified URL as claim name:
```json
"http://www.ExamplePlatformVendor.com/session": {
  "id": "89023sj890dju080"
}
```

## Full example JWT payload

See Appendix E of source spec for the complete `LtiResourceLinkRequest` JSON, sent as:

```http
POST https://tool.example.com/launch/
Content-Type: application/x-www-form-urlencoded

id_token=eyJhbGci...
```

## Related pages

- [[lti-launch-flow]]
- [[deployment-id]]
- [[resource-link]]
- [[context]]
- [[roles]]
- [[custom-parameters]]
