# Resource Link

**Summary**: A Resource Link is an LTI Link bound to a specific tool resource, identified by a platform-wide unique `resource_link_id`.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## LTI Link vs Resource Link

**LTI Link** — a reference to a tool stored by the platform. Contains a URL plus metadata. Not just a hyperlink — may carry data required for launch. Each LTI Link is associated with exactly one `deployment_id`.

**Resource Link** — an LTI Link that is associated with a specific resource (content item). Has a `resource_link_id`. This is the kind used in `LtiResourceLinkRequest` launches.

## resource_link_id properties

- Platform-wide unique identifier (unique within `deployment_id`)
- Stable — must not change for a given link placement
- Max 255 ASCII characters, case-sensitive
- **MUST change** if the link is copied or exported from one system/context and imported into another

## Multiple links, one context

All LTI links within a context share the same `context_id`. Each gets a distinct `resource_link_id`. The Tool uses `resource_link_id` to differentiate content per placement — e.g., showing a resource picker to instructors when first launching from a new link.

```
Context (context_id: "c1d887f0-...")
  ├─ Resource Link 1 (resource_link_id: "200d101f-...")
  ├─ Resource Link 2 (resource_link_id: "ab3c4d5e-...")
  └─ Resource Link 3 (resource_link_id: "ff912300-...")
```

A platform MAY display multiple instances of the same LTI Link on one page.

## In the JWT

```json
"https://purl.imsglobal.org/spec/lti/claim/resource_link": {
  "id": "200d101f-2c14-434a-a0f3-57c2a42369fd",
  "description": "Assignment to introduce who you are",
  "title": "Introduction Assignment"
}
```

Only `id` is required. `description` and `title` are optional.

## Related pages

- [[lti-launch-flow]]
- [[jwt-claims]]
- [[context]]
- [[deployment-id]]
