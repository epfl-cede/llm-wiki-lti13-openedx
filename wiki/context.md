# Context

**Summary**: A Context groups resources and users under a shared identity — typically a course, section, or group.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## Definition

LTI uses "context" where you might expect "course". A context is any collection of resources with a common set of users and roles. Could be a course, group, section, or other organizational unit.

## Context ID

`context.id` — stable, unique within `deployment_id` (recommended also unique within `iss`). Max 255 ASCII characters, case-sensitive. All LTI links within a context share this ID.

## Context type vocabulary

Derived from LIS v2.0. Use full URIs (simple names and URNs deprecated):

| Type | URI |
|------|-----|
| Course Template | `http://purl.imsglobal.org/vocab/lis/v2/course#CourseTemplate` |
| Course Offering | `http://purl.imsglobal.org/vocab/lis/v2/course#CourseOffering` |
| Course Section | `http://purl.imsglobal.org/vocab/lis/v2/course#CourseSection` |
| Group | `http://purl.imsglobal.org/vocab/lis/v2/course#Group` |

Deprecated (backward compat only): simple names (`CourseTemplate`) and URNs (`urn:lti:context-type:ims/lis/CourseTemplate`).

## In the JWT

Optional claim. Best practice: always include it.

```json
"https://purl.imsglobal.org/spec/lti/claim/context": {
  "id": "c1d887f0-a1a3-4bca-ae25-c375edcc131a",
  "label": "CPS 435",
  "title": "CPS 435 Learning Analytics",
  "type": ["http://purl.imsglobal.org/vocab/lis/v2/course#CourseOffering"]
}
```

If `type` present, MUST include at least one URI from the context type vocabulary above. Can include types from other namespaces using fully-qualified URIs.

## Custom variables for context

Available substitution variables: `Context.id`, `Context.type`, `Context.label`, `Context.title`, `Context.sourcedId`, `Context.org`, `Context.id.history`, `Context.gradeLevels.oneRoster`, `Context.gradeLevels.*`.

`Context.id.history` — comma-separated list of previous context IDs (from copy/import history), most recent first.

See [[custom-parameters]].

## Related pages

- [[resource-link]]
- [[jwt-claims]]
- [[roles]]
- [[custom-parameters]]
